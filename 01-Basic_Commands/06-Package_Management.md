# 06. 软件管理 (Ubuntu/Debian 体系)

在 Ubuntu 和 Debian 体系中，软件包管理主要依赖于 `APT` (Advanced Package Tool) 前端工具和底层的 `dpkg`。

## 1. APT 高级包管理工具

现代 Ubuntu 推荐使用 `apt` 命令替代旧的 `apt-get`，因为它整合了常用功能，自带进度条，而且提示更友好。

### 常用命令

```bash
# 1. 更新本地的软件包索引缓存 (极其重要！每次安装新软件前必须运行)
sudo apt update

# 2. 搜索软件包
apt search nginx

# 3. 查看软件包的详细信息 (版本、依赖等)
apt show nginx

# 4. 安装软件包
sudo apt install nginx
# -y 参数可以自动回答 yes，常用于脚本自动化部署
sudo apt install -y docker.io

# 5. 卸载软件包 (保留配置文件)
sudo apt remove nginx

# 6. 完全卸载软件包 (连带配置文件一起删，慎用)
sudo apt purge nginx

# 7. 升级系统中所有可升级的软件
sudo apt upgrade

# 8. 清理不再需要的自动安装的依赖包 (帮你腾出磁盘空间)
sudo apt autoremove
```

## 2. 软件源 (Repositories) 与 PPA

Ubuntu 官方源里的软件通常求稳，版本较旧。如果你需要最新版的软件，经常需要添加 PPA (Personal Package Archive) 或者第三方的官方源。

### PPA 操作
```bash
# 添加 PPA (例如添加 PHP 的流行源)
sudo add-apt-repository ppa:ondrej/php
# 添加后别忘了 update
sudo apt update

# 删除 PPA
sudo add-apt-repository --remove ppa:ondrej/php
```

### 软件源配置文件
Ubuntu 的默认源配置文件在 `/etc/apt/sources.list`。
第三方源的配置通常放在 `/etc/apt/sources.list.d/` 目录下。国内服务器为了加速，通常会把官方源替换为阿里云或清华源。

## 3. DPKG 底层包管理

当你下载了一个独立的 `.deb` 安装包文件时，`apt` 是装不了它的，必须用 `dpkg`。

```bash
# 安装一个 .deb 软件包
sudo dpkg -i package_name.deb

# 注意：dpkg 安装经常会遇到“缺少依赖”的报错。
# 解决套路：先执行 dpkg -i 安装报错后，立刻执行下面的命令，apt 会自动帮你把缺的依赖补齐！
sudo apt --fix-broken install

# 查看系统中已安装的所有包
dpkg -l

# 查看某个已安装的包包含了哪些文件，安装在什么路径下
dpkg -L nginx
```
