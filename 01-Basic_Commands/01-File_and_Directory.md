# 01. 文件与目录管理

在 Linux 中，“一切皆文件”。掌握文件的增删改查是基础中的基础。

## 1. 目录导航与查看

### `pwd` (Print Working Directory)
显示当前所在的绝对路径。
```bash
pwd
```

### `cd` (Change Directory)
切换目录。
```bash
cd /var/log    # 切换到绝对路径
cd ..          # 返回上一级目录
cd ~           # 切换到当前用户的家目录 (比如 /home/user)
cd -           # 切换回上一次所在的目录 (非常实用！)
```

### `ls` (List)
列出目录内容。
**生产环境高频组合：**
```bash
ls -l          # 长格式列表（显示权限、所有者、大小、时间）
ls -la         # 包含隐藏文件（以 . 开头的文件）
ls -lh         # 人类可读的格式显示大小（比如用 K, M, G 替代字节）
ls -lrt        # 按修改时间反向排序（最新修改的文件在最下面，查日志最常用！）
```

## 2. 文件与目录操作

### `mkdir` (Make Directory)
创建目录。
```bash
mkdir my_folder
mkdir -p a/b/c # -p 递归创建，如果父目录不存在自动创建，存在也不报错（写脚本必带）
```

### `touch`
创建一个空文件，或者更新已有文件的时间戳。
```bash
touch new_file.txt
```

### `cp` (Copy)
复制文件或目录。
```bash
cp source.txt dest.txt
cp -r /source_dir /dest_dir   # -r 递归复制目录
cp -p source.txt dest.txt     # -p 保留文件的属性（时间、权限、所有权），备份时常用
```

### `mv` (Move)
移动文件/目录，或者重命名。
```bash
mv old_name.txt new_name.txt  # 重命名
mv file.txt /tmp/             # 移动
```

### `rm` (Remove)
删除文件或目录。**警告：Linux 没有回收站，删除后很难恢复！**
```bash
rm file.txt
rm -r my_folder               # 删除目录
rm -rf my_folder              # 强制递归删除，不提示！(慎用)
```

## 3. 链接 (Links)

### `ln` (Link)
创建软链接（类似 Windows 快捷方式）或硬链接。生产中软链接极度常用（例如将新版本的程序目录链接到固定名称）。
```bash
# 创建软链接 (Symbolic Link)
ln -s /path/to/real_target /path/to/link_name

# 例子：把 Nginx 配置链接到启用目录
ln -s /etc/nginx/sites-available/my_site /etc/nginx/sites-enabled/

# 创建硬链接 (Hard Link，不能跨分区，不能链接目录)
ln real_file hard_link
```

## 4. 查找与打包

### `find`
极其强大的搜索工具。
```bash
find /var/log -name "*.log"            # 按文件名查找
find / -size +1G                       # 查找大于 1GB 的大文件
find /tmp -mtime +7                    # 查找修改时间在 7 天以前的文件
# 高级用法：查找并删除 7 天前的临时文件
find /tmp/my_app -name "*.tmp" -mtime +7 -delete
```

### `tar` (Tape Archive)
打包与压缩。
**高频组合（记住 zcvf 和 zxvf）：**
```bash
# 压缩 (Create)
tar -zcvf backup.tar.gz /etc/nginx/    # z: gzip压缩, c: 创建, v: 显示过程, f: 指定文件名

# 解压 (Extract)
tar -zxvf backup.tar.gz -C /tmp/       # x: 解压, -C: 指定解压到的目录
```
