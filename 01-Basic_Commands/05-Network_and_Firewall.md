# 05. 网络诊断与防火墙 (Ubuntu 特色)

网络问题是运维最头疼的。掌握这些工具，你就能看透网络请求的来龙去脉。

## 1. 网络连通性测试

### `ping`
测试与目标主机的网络层（ICMP）是否连通。
```bash
ping 8.8.8.8
ping google.com
# Ubuntu 默认会一直 ping，按 Ctrl+C 终止，或者用 -c 指定次数：
ping -c 4 google.com
```

### `curl`
极强大的终端 HTTP 请求工具。常用来测试 Web 接口。
```bash
# 打印网页源码
curl http://example.com

# 查看 HTTP 响应头 (-I)
curl -I https://example.com

# 发送 POST 请求并带 JSON 数据
curl -X POST -H "Content-Type: application/json" -d '{"key":"value"}' http://api.com/data
```

## 2. 路由与 DNS 诊断

### `traceroute`
追踪数据包到达目标主机所经过的路由节点。
```bash
# 需要提前安装: sudo apt install traceroute
traceroute google.com
```

### `dig`
DNS 诊断神器。比旧的 `nslookup` 提供更详细的信息。
```bash
# 查询域名的 A 记录
dig google.com

# 指定通过某个 DNS 服务器查询（比如 8.8.8.8）
dig @8.8.8.8 google.com
```

## 3. 端口与连接状态监控

### `netstat` / `ss`
查看本机的网络连接、路由表、接口统计等。现代 Linux 推荐使用 `ss`，它比 `netstat` 更快。
```bash
# 【黄金组合】查看当前系统正在监听哪些 TCP 和 UDP 端口：
ss -tulnp
# 或者用旧的：
netstat -tulnp
# t: TCP, u: UDP, l: listening 状态, n: 不解析域名(直接显示数字 IP), p: 显示进程 PID 和名字

# 查看所有已建立的连接
ss -s
```

## 4. 抓包神器

### `tcpdump`
终极杀器。当你不确定网络包到底有没有过来，或者内容对不对时用它。
```bash
# 抓取网卡 eth0 上目的或源端口为 80 的所有包
sudo tcpdump -i eth0 port 80

# 抓取和特定 IP 的通信包，并保存到文件中供 Wireshark 分析
sudo tcpdump host 192.168.1.100 -w capture.pcap
```

## 5. Ubuntu 简单防火墙 (UFW)

Ubuntu 为了简化传统的 `iptables` 配置，推出了 UFW (Uncomplicated Firewall)。生产环境强烈建议开启！

```bash
# 查看防火墙状态
sudo ufw status
# 更详细的状态，带规则编号
sudo ufw status numbered

# 【极其危险，一定要先放行 SSH 再开启！】
sudo ufw allow ssh     # 或 sudo ufw allow 22/tcp
sudo ufw enable        # 开启防火墙

# 放行特定端口
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 允许特定 IP 访问任何端口
sudo ufw allow from 192.168.1.50

# 删除某条规则 (通过 numbered 查到的编号)
sudo ufw delete 2
```
