# 07. 服务管理 (Systemd)

在现代 Linux (包括 Ubuntu 16.04 以后版本) 中，所有后台服务（守护进程）都由 `systemd` 这个超级进程统一接管。作为运维，你每天必须与之打交道。

## 1. 服务控制 (systemctl)

`systemctl` 是 `systemd` 的前端主命令。

```bash
# 启动服务
sudo systemctl start nginx

# 停止服务
sudo systemctl stop nginx

# 重启服务 (中断连接)
sudo systemctl restart nginx

# 重新加载配置 (平滑重载，不中断现有连接，生产环境修改配置后首选！)
sudo systemctl reload nginx

# 查看服务状态 (非常重要！排错第一步看这里)
sudo systemctl status nginx
# 提示：按 'q' 退出状态查看界面
```

## 2. 开机自启管理

```bash
# 设置服务开机自动启动
sudo systemctl enable nginx

# 取消开机自动启动
sudo systemctl disable nginx

# 检查某个服务是否配置了开机自启
systemctl is-enabled nginx
```

## 3. 日志管理 (journalctl)

以前 Linux 的日志散落在 `/var/log/` 下的各个文件中。现在 `systemd` 提供了一个集中的日志管理工具 `journalctl`。如果 `systemctl status` 看不出错误，就来这里查。

```bash
# 查看某个特定服务的所有日志
sudo journalctl -u nginx

# 实时滚动查看日志 (类似 tail -f)
sudo journalctl -u nginx -f

# 查看当天的所有系统错误日志
sudo journalctl -p err --since today

# 查看内核日志 (等同于 dmesg 命令)
sudo journalctl -k
```

## 4. 高级：重载 systemd 守护进程

当你自己编写或修改了 `/etc/systemd/system/` 下的 `.service` 配置文件后，必须告诉 `systemd` 重新读取配置，否则你的修改不会生效。

```bash
sudo systemctl daemon-reload
```
