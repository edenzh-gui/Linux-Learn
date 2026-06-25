# 实验 04: 系统目录备份与恢复实战

**目标:** 使用 `tar` 命令结合时间戳，写一个自动化打包备份的脚本。

## 第一步：准备模拟数据
我们创建一个模拟的“重要业务数据”目录。
```bash
mkdir -p /tmp/important_data/users
touch /tmp/important_data/users/user_{1..10}.txt
echo "secret info" > /tmp/important_data/config.ini

# 创建一个专门存放备份文件的目录
mkdir -p /tmp/backups
```

## 第二步：编写备份脚本
在当前目录下创建一个叫 `backup.sh` 的脚本。
```bash
nano backup.sh
```

写入内容：
```bash
#!/bin/bash

# 定义源目录和备份目标目录
SOURCE_DIR="/tmp/important_data"
BACKUP_DIR="/tmp/backups"

# 获取当前时间，格式为 年月日_时分秒 (例如 20231024_153000)
# 在 Shell 中执行命令并把结果赋值给变量，用 $(命令) 的形式
CURRENT_TIME=$(date +"%Y%m%d_%H%M%S")

# 定义最终的备份压缩包名字
BACKUP_FILE="${BACKUP_DIR}/data_backup_${CURRENT_TIME}.tar.gz"

echo "开始备份 ${SOURCE_DIR} 到 ${BACKUP_FILE} ..."

# 执行打包压缩
# z: gzip格式, c: create创建, v: verbose显示过程, f: file指定文件名
tar -zcvf "$BACKUP_FILE" "$SOURCE_DIR"

# 检查上一条命令的执行状态 ($? 存放上一条命令的返回码，0 代表成功)
if [ $? -eq 0 ]; then
    echo "备份成功！"
else
    echo "备份失败，请检查错误！"
fi
```
保存并退出，然后赋予执行权限：
```bash
chmod +x backup.sh
```

## 第三步：运行并验证
```bash
# 执行备份脚本
./backup.sh

# 查看备份目录，应该多了一个以时间命名的 tar.gz 文件
ls -l /tmp/backups/
```

## 第四步：模拟灾难与恢复
糟糕！某个新手运维不小心把原始目录删了！
```bash
# 删库跑路
rm -rf /tmp/important_data

# 检查，数据真的没了
ls /tmp/important_data
```

别慌，我们有备份。
```bash
# 找到你刚创建的那个备份文件名，替换到下面的命令中
tar -zxvf /tmp/backups/data_backup_XXXXXX_XXXXXX.tar.gz -C /

# 验证数据是否恢复 (注意 tar 默认打包是带绝对路径的，所以解压到 / 根目录就能恢复原状)
ls /tmp/important_data/users/
```
**数据成功救回，避免了被祭天的命运！**
