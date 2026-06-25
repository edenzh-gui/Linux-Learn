# SOP 03: 搭建 LEMP (Linux, Nginx, MySQL, PHP/Python) 环境

LEMP (过去常被称为 LAMP，只是把 Nginx 换成了 Apache) 是最经典的 Web 服务器架构。
即使现在是容器化的时代，掌握在宿主机上原生搭建 LEMP 的过程，对于理解 Web 服务的请求链路和配置文件极其重要。

此 SOP 以部署 Nginx + MySQL + Python (通过 Gunicorn) 为例。

---

## 步骤 1: 更新系统与安装基础组件
```bash
sudo apt update
sudo apt upgrade -y
```

## 步骤 2: 安装 Nginx (Web 服务器)
Nginx 负责接收用户的 HTTP/HTTPS 请求，处理静态资源，并把动态请求转发给后端的 Python/PHP。
```bash
sudo apt install nginx -y

# 验证状态
sudo systemctl status nginx
# 配置防火墙放行
sudo ufw allow 'Nginx Full'  # 包含 80 和 443 端口
```

## 步骤 3: 安装 MySQL (数据库)
```bash
sudo apt install mysql-server -y

# 运行安全初始化脚本（非常重要！）
sudo mysql_secure_installation
# 它会问你几个问题：
# 1. 验证密码插件 (建议 n)
# 2. 设置 root 密码
# 3. 移除匿名用户 (y)
# 4. 禁止 root 远程登录 (y)
# 5. 移除 test 数据库 (y)
# 6. 重新加载权限表 (y)
```

## 步骤 4: 部署后端应用 (以 Python 为例)
我们使用 Python 结合 Gunicorn 来提供后端服务。
```bash
# 安装 Python3 和虚拟环境工具
sudo apt install python3-pip python3-venv -y

# 创建项目目录
mkdir ~/my_app && cd ~/my_app
python3 -m venv venv
source venv/bin/activate

# 在虚拟环境中安装 Flask 和 Gunicorn
pip install flask gunicorn

# 创建一个简单的 app.py
cat <<EOF > app.py
from flask import Flask
app = Flask(__name__)
@app.route('/')
def hello():
    return "Hello from LEMP Stack!"
if __name__ == '__main__':
    app.run()
EOF

# 测试 Gunicorn 运行
# gunicorn --bind 0.0.0.0:8000 app:app
# (如果能访问说明代码没问题，按 Ctrl+C 退出，因为我们要把它做成系统服务)
```

## 步骤 5: 配置 Gunicorn 为 Systemd 服务
*(详细解释请参考 SOP 04)*
```bash
sudo nano /etc/systemd/system/myapp.service
```
写入：
```ini
[Unit]
Description=Gunicorn instance to serve myapp
After=network.target

[Service]
User=soda
Group=www-data
WorkingDirectory=/home/soda/my_app
Environment="PATH=/home/soda/my_app/venv/bin"
ExecStart=/home/soda/my_app/venv/bin/gunicorn --workers 3 --bind unix:myapp.sock -m 007 app:app

[Install]
WantedBy=multi-user.target
```
启动服务：
```bash
sudo systemctl start myapp
sudo systemctl enable myapp
```

## 步骤 6: 配置 Nginx 反向代理
现在 Nginx 还要把请求转给 Gunicorn。
```bash
sudo nano /etc/nginx/sites-available/myapp
```
写入：
```nginx
server {
    listen 80;
    server_name your_domain.com_or_IP; # 替换成你的 IP 或域名

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/soda/my_app/myapp.sock;
    }
}
```
激活配置并重启 Nginx：
```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled
# 检查配置语法是否有误
sudo nginx -t
sudo systemctl restart nginx
```
**大功告成！打开浏览器访问你的 IP 即可看到 "Hello from LEMP Stack!"**
