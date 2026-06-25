# 实验 02: Nginx 日志分析大挑战

**目标:** 熟练掌握文本三剑客 (`grep`, `awk`) 和排序去重工具 (`sort`, `uniq`)，能够在海量日志中迅速定位恶意 IP。

## 任务背景
你的 Web 服务器突然变得很卡，运维人员怀疑有人在进行恶意 CC 攻击（短时间内发起大量请求）。你需要在一份访问日志中，找出访问频率最高的 Top 5 个 IP 地址。

## 第一步：准备模拟日志
在当前目录下创建一个叫 `access.log` 的文件，把下面这段模拟日志粘进去（你可以直接在终端执行 `cat <<EOF > access.log ... EOF`，或者用 nano/vim 创建）：

```bash
cat <<EOF > access.log
192.168.1.100 - - [10/Oct/2023:13:55:36] "GET /index.html HTTP/1.1" 200
10.0.0.5 - - [10/Oct/2023:13:55:37] "GET /api/data HTTP/1.1" 200
192.168.1.100 - - [10/Oct/2023:13:55:38] "GET /login HTTP/1.1" 401
172.16.0.2 - - [10/Oct/2023:13:55:39] "GET /index.html HTTP/1.1" 200
192.168.1.100 - - [10/Oct/2023:13:55:40] "POST /login HTTP/1.1" 401
10.0.0.5 - - [10/Oct/2023:13:55:41] "GET /images/logo.png HTTP/1.1" 200
192.168.1.100 - - [10/Oct/2023:13:55:42] "POST /login HTTP/1.1" 401
192.168.1.100 - - [10/Oct/2023:13:55:43] "POST /login HTTP/1.1" 401
10.0.0.5 - - [10/Oct/2023:13:55:44] "GET /style.css HTTP/1.1" 200
172.16.0.3 - - [10/Oct/2023:13:55:45] "GET /index.html HTTP/1.1" 200
EOF
```

## 第二步：分析拆解

我们的目标是：提取出每一行的 IP -> 统计每个 IP 出现的次数 -> 按次数从大到小排序 -> 取出前 5 名。

**1. 提取 IP 地址**
观察日志，IP 地址都在第一列。Nginx 默认以空格分隔。用 `awk` 提取第一列：
```bash
cat access.log | awk '{print $1}'
```

**2. 排序 (Sort)**
在使用 `uniq` 统计前，必须先按字母顺序把相同的 IP 挨在一起。
```bash
cat access.log | awk '{print $1}' | sort
```

**3. 统计去重 (Uniq)**
使用 `uniq -c` 统计相邻重复行的次数。
```bash
cat access.log | awk '{print $1}' | sort | uniq -c
```
*你会看到输出类似： ` 3 10.0.0.5`*

**4. 再次排序，这次按数字降序**
`-n` 表示按数字大小排，`-r` 表示降序 (Reverse)。
```bash
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr
```

**5. 取前 5 名**
交给 `head` 命令。
```bash
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -n 5
```

**这就是运维人员排查攻击时最经典的“一句话脚本（One-liner）”！**

## 进阶思考
如果让你只统计那些返回状态码是 `401`（表示密码错误/未授权）的 IP，命令该怎么改？
*(提示：先用 grep 过滤包含 401 的行，再交给 awk 提取 IP)*
