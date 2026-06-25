# SOP 04: 创建和管理自定义 Systemd 服务

经常有开发丢给你一个脚本说：“运维大哥，帮我把这个跑起来，而且机器重启了也要能自动跑，崩溃了也要自己拉起来。”
这时候千万不要用 `nohup xxx &` 糊弄，标准的工业级做法是给它写一个 Systemd 的 `.service` 文件。

---

## 场景假设
你有一个简单的脚本 `/opt/my_script/worker.sh`，它需要常驻后台运行。

## 步骤 1: 确保脚本有可执行权限
```bash
sudo chmod +x /opt/my_script/worker.sh
```

## 步骤 2: 创建 Unit 配置文件
Systemd 的服务配置文件通常放在 `/etc/systemd/system/` 目录下。我们创建一个名为 `myworker.service` 的文件。

```bash
sudo nano /etc/systemd/system/myworker.service
```

## 步骤 3: 编写配置内容 (背诵模板)
以下是一个涵盖了 90% 生产需求的黄金模板，请根据注释修改：

```ini
[Unit]
Description=My Background Worker Service   # 服务的一句话描述
After=network.target                       # 表明要在网络服务启动后再启动本服务

[Service]
# --- 核心配置 ---
Type=simple                                # 默认类型，适用于大多数前台运行不退出的程序
ExecStart=/opt/my_script/worker.sh         # 启动命令 (必须是绝对路径！)
# 如果需要传参，写在这里：ExecStart=/usr/bin/python3 /opt/my_app/main.py --prod

# --- 权限配置 (非常重要，不要用 root 跑业务程序) ---
User=www-data                              # 指定以哪个用户运行
Group=www-data                             # 指定用户组
WorkingDirectory=/opt/my_script            # 程序运行的当前工作目录

# --- 环境变量配置 ---
# Environment="FLASK_ENV=production"
# EnvironmentFile=/opt/my_script/.env      # 如果变量多，推荐从文件加载

# --- 崩溃重启策略 (运维最爱) ---
Restart=always                             # 总是自动重启 (包括崩溃退出)
RestartSec=5                               # 重启前等 5 秒，防止频繁崩溃导致把 CPU 跑满

# --- 日志配置 ---
# 默认情况 systemd 会把标准输出(stdout)收集到 journalctl 中。
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=myworker                  # 在日志中的标签名

[Install]
# 表明这是一个需要开机自启的服务，挂载在多用户系统启动的 target 下
WantedBy=multi-user.target
```

## 步骤 4: 重载配置并启动
每次修改或新建 `.service` 文件后，必须让 Systemd 重新扫描一次：
```bash
sudo systemctl daemon-reload
```

启动并设置开机自启：
```bash
sudo systemctl start myworker
sudo systemctl enable myworker
```

## 步骤 5: 验证与排错
```bash
# 查看状态（必须是 active (running) 绿色的）
sudo systemctl status myworker

# 如果状态是 failed，立刻查日志：
sudo journalctl -u myworker -n 50 -f
```
