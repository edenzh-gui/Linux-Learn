# SOP 07: NFS 服务端与客户端搭建

**场景：** 你有两台服务器，Web 服务器（A）和存储服务器（B）。你想让 Web 服务器（A）上的应用像读写本地磁盘一样，读写存储服务器（B）上的文件（例如用户上传的头像）。
**方案：** 在 B 上搭建 NFS 服务端，在 A 上作为 NFS 客户端挂载。

---

## Part 1: 在存储服务器 (B) 上搭建 NFS 服务端

假设 B 的 IP 是 `192.168.1.100`。

### 1. 安装 NFS 内核服务器
```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```

### 2. 创建并配置共享目录
我们打算把 `/data/nfs_share` 分享出去。
```bash
sudo mkdir -p /data/nfs_share

# 修改权限，确保客户端写入时不会因为权限不足被拒绝 (生产环境建议将属主改为专门的用户，比如 nobody:nogroup)
sudo chown nobody:nogroup /data/nfs_share
sudo chmod 777 /data/nfs_share
```

### 3. 配置分享规则 (/etc/exports)
编辑 NFS 的核心配置文件。
```bash
sudo nano /etc/exports
```
在文件末尾添加规则：
```text
# 允许特定 IP (192.168.1.50，假设是 Web 服务器 A 的 IP) 读写访问
/data/nfs_share 192.168.1.50(rw,sync,no_subtree_check)

# 如果想允许整个 192.168.1.0/24 网段：
# /data/nfs_share 192.168.1.0/24(rw,sync,no_subtree_check)
```
*参数解释：*
- `rw`: 可读写。
- `sync`: 同步写入磁盘（数据更安全，但稍慢）。相对于 `async`。
- `no_subtree_check`: 禁用子树检查，提高可靠性。

### 4. 应用配置并重启服务
```bash
# 导出分享目录
sudo exportfs -a
# 重启 NFS 服务
sudo systemctl restart nfs-kernel-server
# 如果开启了 UFW，别忘了放行 NFS 端口
sudo ufw allow from 192.168.1.50 to any port nfs
```

---

## Part 2: 在 Web 服务器 (A) 上挂载 NFS

假设 A 的 IP 是 `192.168.1.50`。

### 1. 安装 NFS 客户端
在 Ubuntu 上，客户端工具叫 `nfs-common`。
```bash
sudo apt update
sudo apt install nfs-common -y
```

### 2. 创建本地挂载点并临时测试挂载
```bash
# 创建本地的空目录
sudo mkdir -p /mnt/shared_data

# 测试挂载 (将 B 的分享目录挂载到 A 的本地目录)
sudo mount -t nfs 192.168.1.100:/data/nfs_share /mnt/shared_data
```
*验证：* 在 A 上执行 `df -h`，你应该能看到一条来自 192.168.1.100 的挂载记录。在 A 上的 `/mnt/shared_data` 创建一个文件，去 B 服务器上看看有没有出现。

### 3. 配置开机自动挂载 (/etc/fstab)
临时挂载重启就没了。配置 `fstab` 永久生效。
**警告：NFS 如果挂了，客户端如果死等会导致系统卡死。所以参数要配置好！**

```bash
sudo nano /etc/fstab
```
在末尾添加：
```text
192.168.1.100:/data/nfs_share  /mnt/shared_data  nfs  defaults,timeo=900,retrans=5,_netdev  0 0
```
*参数解释：*
- `timeo` 和 `retrans`: 设置超时和重传次数，防止 NFS 服务端宕机时客户端无期限死等。
- `_netdev`: 告诉系统这是一个网络设备，必须等网络服务启动后再挂载它。

配置完毕后，执行 `sudo mount -a` 验证一下 `/etc/fstab` 语法是否正确！
