# 实验 03: UFW 防火墙模拟实战

**目标:** 熟悉 Ubuntu UFW 防火墙的基础配置，学会如何阻挡危险端口，放行安全端口。

*(注意：如果你是在远程连接真实的云服务器做这个实验，请务必小心不要把自己挡在外面（断开 SSH）！确保第一条规则总是允许 SSH。本地虚拟机或 WSL 无此风险。)*

## 第一步：重置防火墙并允许 SSH (生命线！)
```bash
# 重置 UFW 为初始状态（所有进站阻挡，所有出站允许）
sudo ufw reset

# 立即允许 SSH 端口，防止自己被踢掉
sudo ufw allow ssh 
# 或者 sudo ufw allow 22/tcp
```

## 第二步：启用防火墙并查看状态
```bash
# 启用防火墙 (输入 y 确认)
sudo ufw enable

# 查看当前状态和规则
sudo ufw status verbose
```
此时你的服务器只允许 22 端口，别人试图访问 80 (HTTP) 会被全部拒绝。

## 第三步：模拟业务上线，放行 Web 端口
假设你刚部署了 Nginx。
```bash
# 放行 80 (HTTP) 和 443 (HTTPS)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

sudo ufw status
```

## 第四步：应对特定 IP 攻击 (封禁)
在实验 2 中，我们发现 `192.168.1.100` 这个 IP 一直在疯狂尝试登录我们的后台。我们要在防火墙层面将其拉黑。
```bash
# 拒绝来自特定 IP 的所有流量
sudo ufw deny from 192.168.1.100

sudo ufw status
```

## 第五步：高级规则 - 仅允许公司 IP 访问数据库
数据库 (MySQL 默认 3306 端口) 绝对不应该完全暴露在公网。假设公司办公室的固定出口 IP 是 `203.0.113.50`。
```bash
# 允许特定 IP 访问特定端口
sudo ufw allow from 203.0.113.50 to any port 3306

sudo ufw status
```

## 第六步：清理与收尾
如果你想删除某条规则，最安全的方法是通过编号删除：
```bash
# 查出规则前面的编号
sudo ufw status numbered

# 删除编号为 2 的规则 (提示：删除前仔细看准了！)
sudo ufw delete 2
```
