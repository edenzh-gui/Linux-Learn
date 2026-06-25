# 04. 用户与权限管理

Linux 是多用户操作系统。权限控制是其安全模型的基石。

## 1. 用户与用户组管理

### `useradd` & `usermod`
```bash
# 创建新用户（不带家目录）
sudo useradd bob

# 创建新用户并自动创建家目录 (-m)，指定默认 shell 为 bash (-s)
sudo useradd -m -s /bin/bash alice

# 修改用户：把 alice 加入到 sudo 用户组 (附加组用 -aG)
sudo usermod -aG sudo alice
```

### `passwd`
设置或修改密码。
```bash
# 修改自己的密码
passwd

# root 修改别人的密码
sudo passwd alice
```

### `su` & `sudo`
```bash
# 切换用户
su - alice      # 连带环境变量一起切换
su -            # 默认切换到 root 账户

# 以 root 权限执行命令（推荐方式，不用暴露 root 密码）
sudo systemctl restart nginx
```

## 2. 传统权限控制 (UGO 模型)

Linux 的文件权限分三组：Owner(属主), Group(属组), Others(其他人)。
权限分三种：r(读 4), w(写 2), x(执行 1)。

查看权限：`ls -l` 输出的如 `-rwxr-xr--`。
解析：
- 第 1 位：文件类型（`-` 普通文件, `d` 目录, `l` 链接）。
- 2-4 位 `rwx`：Owner 权限 (4+2+1 = 7)。
- 5-7 位 `r-x`：Group 权限 (4+0+1 = 5)。
- 8-10 位 `r--`：Others 权限 (4+0+0 = 4)。

### `chmod` (Change Mode)
修改文件权限。
```bash
# 数字法 (最常用)：设置文件权限为 755
chmod 755 script.sh

# 字母法：给所有人添加执行权限
chmod +x script.sh
# 仅给属主取消写权限
chmod u-w script.sh
```
*注意：对于目录来说，拥有 `x` (执行) 权限才能 `cd` 进入该目录！*

### `chown` (Change Owner)
修改文件的属主和属组。这在部署 Web 网站时（例如把网站目录所有权交给 `www-data`）非常关键。
```bash
# 改变属主
sudo chown alice file.txt

# 改变属主和属组
sudo chown alice:developers file.txt

# 递归改变目录及其下所有文件的属主属组
sudo chown -R www-data:www-data /var/www/html/
```

## 3. 高级权限 (ACL - 访问控制列表)

当传统的 UGO 模型不够用时（比如你想让 bob 只读，让 charlie 可写，其他人啥都不能干），就需要 ACL。

### `setfacl` & `getfacl`
```bash
# 查看 ACL 权限
getfacl file.txt

# 给指定用户 bob 赋予 rw 权限
setfacl -m u:bob:rw file.txt

# 移除 bob 的专属权限
setfacl -x u:bob file.txt
```
