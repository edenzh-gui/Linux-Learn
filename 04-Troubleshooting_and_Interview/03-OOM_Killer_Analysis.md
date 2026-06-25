# 排障实战 03: 进程神秘消失与 OOM Killer 分析

**报警场景：** 监控系统疯狂报警，你的核心业务进程（比如 MySQL 数据库或一个消耗大量内存的 Java 跑批服务）突然不见了！没有留下任何错误日志，也没有人执行过 `kill` 命令。它就像蒸发了一样。

## 1. 嫌疑人锁定：内核 OOM Killer
在 Linux 系统中，当系统的物理内存和 Swap 交换区都被耗尽，内核为了防止整个操作系统崩溃，会激活一个叫 **OOM (Out Of Memory) Killer** 的机制。
它会挑选一个“最胖”（占用内存最多）且“最不重要”（比如不是系统关键守护进程）的进程，直接给它发 `SIGKILL (信号 9)` 将其秒杀，以释放内存。

## 2. 寻找作案证据 (dmesg)
由于是被内核强制杀死的，应用程序根本来不及写自己的 error.log。你必须去系统内核日志里找证据。

```bash
# 查看内核环形缓冲区的日志，并过滤 oom 或者 killed 关键字 (忽略大小写)
dmesg -T | grep -i 'oom\|killed'

# 或者查看 /var/log/syslog (Ubuntu/Debian)
grep -i "Out of memory" /var/log/syslog
```
**典型的作案现场输出：**
```text
[Tue Oct 24 15:30:12 2023] Out of memory: Killed process 12345 (mysqld) total-vm:4500124kB, anon-rss:3200100kB, file-rss:0kB, shmem-rss:0kB, UID:106 pgtables:8024kB oom_score_adj:0
```
看到这行日志，破案了。你的 MySQL 是因为内存不足被内核杀掉的。

## 3. 为什么内存会被耗尽？
1. **内存泄漏：** 你的业务代码有 Bug，不断申请内存但不释放。这种需要开发去拉内存 Dump 分析。
2. **流量突增：** 真实流量超出了服务器的物理承载上限。
3. **参数配置错误：** 比如给 MySQL 配置的 `innodb_buffer_pool_size` 甚至大过了系统的物理内存。

## 4. 如何调整与预防？

### 调整 OOM Score (免死金牌)
内核是根据 `oom_score` 来选妃的，分数越高的进程越容易被杀。你可以手动调整某个核心进程的评分，给它发“免死金牌”。

```bash
# 查看某个进程当前的 OOM Score
cat /proc/12345/oom_score

# 调整 oom_score_adj (范围是 -1000 到 1000)。-1000 表示绝对不杀！
# 将 PID 12345 设置为 -1000
echo -1000 | sudo tee /proc/12345/oom_score_adj
```
*(注意：给业务进程发免死金牌可能会导致内核被迫杀掉 sshd 等关键系统服务，导致你连服务器都登录不上！更稳妥的办法永远是加内存或修代码 Bug。)*

### 开启 Swap 交换区
如果云服务器默认没有开启 Swap，可以考虑开启一点。Swap 是把硬盘当内存用，虽然极其慢，但它能给系统争取到一丝喘息的空间，让你来得及上去排查，而不是直接 OOM。

```bash
# 检查是否开启了 Swap
free -m
# 如果 Swap 那一行全是 0，说明没开启。
```
