# 03. 系统资源与进程管控

服务器慢了卡了怎么办？熟练使用这些命令能帮你一眼看出瓶颈在哪里。

## 1. 宏观系统资源监控

### `uptime`
最快的查看系统负载的方式。
```bash
uptime
# 输出示例： 10:15:32 up 14 days,  3:12,  2 users,  load average: 0.01, 0.05, 0.10
# 最后三个数字是 1分钟、5分钟、15分钟 的平均负载。
# 经验：如果这个数值长期超过 CPU 的逻辑核心数，说明系统面临巨大压力。
```

### `top` & `htop`
`top` 是 Linux 自带的任务管理器，`htop` 是它的炫酷加强版（Ubuntu 通常需要 `apt install htop` 安装）。
```bash
top
# 快捷键：
# 按 '1' 展开所有 CPU 核心的使用率
# 按 'M' 按照内存使用率排序
# 按 'P' 按照 CPU 使用率排序 (默认)
# 按 'q' 退出
```

### `free`
查看内存使用情况。
```bash
free -m    # 以 MB 为单位显示
free -h    # 人类可读格式 (GB, MB)
# 注意：在 Linux 中，系统会积极地将空闲内存用于 Cache/Buffer 来加速磁盘读写。
# 所以真正的“可用内存”请看 "available" 这一列，而不是 "free"。
```

### `vmstat` (Virtual Memory Statistics)
监控整体的系统性能（进程、内存、分页、块 IO、陷阱、CPU 活动）。
```bash
vmstat 1 5   # 每 1 秒刷新一次，共刷新 5 次
# 关注重点列：
# r: 运行队列中等待 CPU 的进程数
# b: 处于不可中断睡眠状态（通常是在等待 I/O）的进程数
# swpd/si/so: 交换区(Swap)使用情况。如果频繁 si/so，说明内存严重不足。
```

## 2. 微观进程管控

### `ps` (Process Status)
抓取当前进程的快照。
```bash
# 黄金组合：查看所有运行中的进程
ps aux

# 配合 grep 查找特定进程（例如找 nginx）
ps aux | grep nginx

# 查看进程树，看谁是谁的爹
ps -ef --forest
```

### `kill` & `killall`
给进程发送信号（最常用的是终止进程）。
```bash
# 正常请求进程退出 (SIGTERM, 信号 15)
kill 1234    # 1234 是进程的 PID

# 强制杀死进程 (SIGKILL, 信号 9)。万不得已再用，可能导致数据丢失！
kill -9 1234

# 根据名字杀死所有相关进程
killall nginx
```

### `lsof` (List Open Files)
Linux 中一切皆文件，包括网络连接。这个命令可以查出“到底是谁占用了这个文件/端口？”
```bash
# 查看哪个进程监听了 8080 端口
lsof -i :8080

# 查看某个进程打开了哪些文件
lsof -p 1234
```
