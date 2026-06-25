# SOP 01: Ubuntu 新服务器安全初始化指南

当我们从云服务商（如阿里云、AWS 等）拿到一台全新的 Ubuntu 服务器时，它通常是以 `root` 用户直接登录，且安全策略非常简陋。
这在生产环境中是**极不安全**的。
此 SOP 定义了上线前的最基础安全配置标准。

## 前置准备
- 一台全新安装的 Ubuntu 服务器。
- 你本机的 SSH 客户端（已生成过 SSH 密钥对，即你电脑上有 `~/.ssh/id_rsa.pub`）。如果没生成过，在你本地电脑终端执行 `ssh-keygen -t rsa -b 4096` 一路回车。

---

## 步骤 1: 使用 Root 登录并更新系统
无论多急，拿到新机器第一件事就是更新软件包。
```bash
ssh root@<你的服务器IP>
# 如果云厂商默认不是 root，比如 AWS 默认是 ubuntu，那就 ssh ubuntu@<IP>，并忽略后续建普通用户的步骤。

# 更新软件源缓存并升级所有系统包
apt update && apt upgrade -y
```

## 步骤 2: 创建普通的运维/开发用户
永远不要用 `root` 跑日常任务。创建一个名为 `soda` 的普通用户（名字可替换）。
```bash
adduser soda
# 系统会提示你设置密码，输入两遍强密码。其他信息（全名等）直接回车跳过。
```

## 步骤 3: 赋予新用户 sudo 权限
将新用户加入 `sudo` 组，让其在必要时拥有管理员权限。
```bash
usermod -aG sudo soda
```

## 步骤 4: 配置免密 SSH 登录 (公钥认证)
这一步最关键！防爆破的第一道防线。
现在**不要退出当前的 root 终端**，在你**自己的本地电脑**开一个新的终端标签页执行：

```bash
# 将你本地电脑的公钥发送到服务器的新用户下面
ssh-copy-id soda@<你的服务器IP>
# 输入刚才给 soda 设置的密码
```
*验证：* 在本地终端输入 `ssh soda@<你的服务器IP>`，如果不需要输入密码就直接登入了，说明成功！

## 步骤 5: 强化 SSH 配置 (禁用 Root 密码登录)
切回你的服务器终端（或者用刚才免密登录的 `soda` 用户执行，前面加 `sudo`）。修改 ssh 配置文件：

```bash
# 推荐使用 nano 或 vim 编辑
sudo nano /etc/ssh/sshd_config
```
找到以下字段并修改：
```text
PermitRootLogin no              # 禁止 root 直接通过 ssh 登录
PasswordAuthentication no       # 彻底关闭密码登录，全员强制用秘钥 (危险：确保你的秘钥登录真成功了再改！)
```
保存并退出后，重启 SSH 服务：
```bash
sudo systemctl restart ssh
```
*测试：* 此时任何人都无法通过猜密码登录你的服务器了。

## 步骤 6: 配置基本防火墙 (UFW)
Ubuntu 自带 `ufw`，非常简单好用。
```bash
# 1. 确保放行 SSH 端口，否则防火墙一开你就会被踢出去并且永远连不上！
sudo ufw allow OpenSSH
# (如果你修改了 SSH 的默认 22 端口，比如改成了 2222，那就用 sudo ufw allow 2222/tcp)

# 2. 启用防火墙
sudo ufw enable
# 提示有可能会中断 SSH，输入 y 继续

# 3. 查看状态
sudo ufw status
```

## 验收完成
至此，你的服务器已经具备了基本的工业级安全标准。关闭所有的 root 终端，以后就使用你本机的密钥，通过 `ssh soda@<IP>` 登录。
