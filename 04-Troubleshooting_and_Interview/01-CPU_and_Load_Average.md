# 排障实战 01: CPU 飙高与 Load Average 异常

**报警场景：** 监控大盘显示服务器的 Load Average 突然超过了 CPU 核心数，同时某核心 CPU 使用率达到 100%。

## 1. 概念澄清：CPU 使用率 vs Load Average
面试必问：**Load Average 高，CPU 使用率一定高吗？**
- **不一定。** Load Average 衡量的是“正在运行（R状态） + 正在等待 CPU + **正在等待不可中断 I/O（D状态）**”的进程数总和。
- 如果是死循环代码，CPU 100%，Load 也会高。
- 如果是磁盘坏了读写极慢，进程都在等 I/O（D状态），此时 CPU 使用率可能只有 5%，但 Load Average 可以飙到 100！

## 2. 排查第一步：找出行凶进程 (top)
```bash
top
# 进去后按大写的 P (按 CPU 使用率排序)
# 看看是哪个 USER 跑的哪个 COMMAND 占用了最多 CPU。记下它的 PID。
```
**如果 Load 很高，但 top 里没有任何进程 CPU 高：**
立刻按 `top` 界面里的 `1` 展开所有 CPU 核心，看看是不是 `wa` (iowait) 非常高。如果是，说明是磁盘瓶颈，去看 `02-D_State_Processes_and_IO.md`。

## 3. 排查第二步：揪出罪魁祸首的线程 (top -H)
一个进程可能有几百个线程。到底是哪个线程在疯狂占用 CPU？
假设上面查到的嫌疑进程 PID 是 `1234`。
```bash
# 查看这个进程下的所有线程的使用情况
top -H -p 1234
# 同样按 P 排序。记下占用 CPU 最高的 线程 ID (TID)，假设是 1240。
```

## 4. 排查第三步：看这个线程到底在干嘛 (strace 或 pidstat)

### 方法 A: 系统调用追踪 (strace)
如果你想看看这个线程到底在调什么底层接口（比如是不是陷入了疯狂的死循环读写文件）。
```bash
# 追踪 PID 为 1240 的线程
sudo strace -p 1240
```
你会看到满屏飞过的系统调用。如果全是 `read` 或 `futex`，那就能提供极大的排错线索。

### 方法 B: 对于 Java/Go 程序 (结合 pstack/jstack)
仅仅知道 TID 是 `1240` 还不够，我们需要看代码的调用栈（堆栈）。
- **对于 Java**:
  1. 将 TID `1240` 转成十六进制：`printf "%x\n" 1240`，得到 `4d8`。
  2. 打印 Java 堆栈：`jstack 1234 | grep -A 20 4d8` (1234 是主进程 PID)。你就能直接看到是哪一行 Java 代码导致的死循环！
- **对于 C/C++**:
  使用 `pstack 1234` 或 `gdb` attach 上去查看。

## 5. 高级杀器：perf (性能剖析)
如果上述方法都不好使，或者你想看一个全局的火焰图。Linux 内核自带的 `perf` 是终极武器。
```bash
sudo apt install linux-tools-common linux-tools-generic

# 记录进程 1234 运行 10 秒钟内的 CPU 指令周期
sudo perf record -p 1234 -g -- sleep 10

# 生成文本报告（能看出哪个函数占用的时间最多）
sudo perf report
```
