# SOP 02: 在 Ubuntu 上安装 Docker 与 Docker Compose

很多网上的教程会教你直接 `apt install docker.io`，但这通常会安装一个非常老旧的版本。
在生产环境中，**永远推荐使用 Docker 官方提供的 APT 仓库**来安装最新稳定版。

## 适用系统
本指南适用于 Ubuntu 20.04 (Focal), 22.04 (Jammy) 及更新版本。

---

## 步骤 1: 卸载旧版本 (如果有)
为了防止冲突，先尝试卸载系统自带的旧包。如果提示没安装，忽略即可。
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

## 步骤 2: 安装依赖工具
允许 `apt` 通过 HTTPS 使用仓库。
```bash
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

## 步骤 3: 添加 Docker 官方 GPG 密钥
这是为了验证下载的软件包是不是真的是 Docker 官方提供的，防止被篡改。
```bash
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```
*(注意：如果你在国内网络环境，下载这个 gpg 文件可能会很慢或超时，可以考虑把 `download.docker.com` 替换为阿里云的镜像站 `mirrors.aliyun.com/docker-ce`)*

## 步骤 4: 设置 APT 官方仓库
将官方仓库地址写入 APT 配置。
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## 步骤 5: 安装 Docker 引擎与 Compose 插件
现在，我们的 APT 已经知道了官方源，可以开始安装最新版了。
```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 步骤 6: 验证安装
```bash
# 验证 Docker 服务状态
sudo systemctl status docker

# 运行 hello-world 测试镜像
sudo docker run hello-world

# 检查 Docker Compose 版本
docker compose version
```

## 步骤 7: 配置非 root 用户执行 Docker (可选但推荐)
默认情况下，运行 docker 命令需要加 `sudo`。把当前用户加入 `docker` 组就可以免密码使用了。
```bash
# 将你的用户（假设叫 soda）加入 docker 组
sudo usermod -aG docker soda
# 注意：你需要退出当前终端并重新 ssh 登录，这个组权限才会生效！
```

## 步骤 8: 配置国内镜像加速 (国内服务器必做)
如果不配置，拉取镜像（如 mysql, nginx 等）会极其缓慢。
```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com"
  ]
}
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```
