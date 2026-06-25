# 实验 01: Shell 脚本基础与批量重命名

**目标:** 编写你的第一个 Shell 脚本，掌握变量、循环和文件处理。

## 任务背景
你的老板给了你一批照片，但是照片的后缀名全是大写的 `.JPG`，系统要求必须是小写的 `.jpg` 才能正确识别。你需要写一个脚本一键帮老板搞定。

## 第一步：生成模拟环境
在终端中执行以下命令，生成 5 个带有大写后缀的测试文件：
```bash
mkdir test_pics && cd test_pics
touch pic1.JPG pic2.JPG holiday.JPG family.JPG
```

## 第二步：编写脚本
创建一个叫 `rename.sh` 的脚本文件：
```bash
nano rename.sh
```

将以下代码贴进去，仔细阅读注释理解每一行的含义：
```bash
#!/bin/bash
# 上面这行叫 shebang，告诉系统用 /bin/bash 来解析执行这个脚本

# 循环当前目录下的所有 .JPG 文件
for file in *.JPG; do
    # 检查文件是否存在（防止目录下没有 .JPG 时报错）
    if [ -f "$file" ]; then
        # 核心逻辑：利用 bash 字符串截取功能，去掉最后的 .JPG，然后拼接新的 .jpg
        # ${file%.JPG} 的意思是：从变量 file 的尾部删掉 ".JPG" 这个字符串
        new_name="${file%.JPG}.jpg"
        
        # 执行重命名
        mv "$file" "$new_name"
        
        # 打印日志
        echo "已将 $file 重命名为 $new_name"
    fi
done
echo "全部搞定，老板！"
```
保存并退出 (Ctrl+O, Enter, Ctrl+X)。

## 第三步：赋予执行权限并运行
在 Linux 中，刚创建的文件默认没有执行权限 (`x`)。
```bash
# 给脚本添加执行权限
chmod +x rename.sh

# 运行脚本（当前目录下的脚本必须加 ./）
./rename.sh

# 查看结果
ls -l
```

**恭喜！你完成了第一个自动化运维脚本！**
