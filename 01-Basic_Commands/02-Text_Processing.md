# 02. 文本处理与“三剑客”

作为运维，每天都在和日志、配置文件打交道。熟练使用文本处理工具，效率能提升十倍。

## 1. 文本查看与基础处理

### `cat` (Concatenate)
一次性打印文件所有内容。适合查看小文件。
```bash
cat /etc/os-release
```

### `less`
分页查看文件，支持搜索。查看大日志的首选。
```bash
less /var/log/syslog
# 在 less 界面中：
# 按 '/' 输入关键字向下搜索，按 'n' 找下一个
# 按 '?' 向下搜索
# 按 'q' 退出
```

### `head` & `tail`
查看文件的开头或结尾。
```bash
head -n 20 file.txt         # 查看前 20 行
tail -n 20 file.txt         # 查看后 20 行

# 【黄金命令】实时滚动监控日志输出
tail -f /var/log/nginx/access.log
```

### `wc` (Word Count)
统计行数、单词数、字节数。
```bash
wc -l file.txt              # 仅统计行数 (最常用)
```

## 2. 强大的“三剑客”

在 Linux 世界，`grep`, `awk`, `sed` 被称为文本处理三剑客。

### 剑客一：`grep` (过滤查找)
按正则表达式搜索文本。
```bash
# 查找包含 ERROR 的行
grep "ERROR" app.log

# -i 忽略大小写
grep -i "error" app.log

# -v 反向匹配（排除）
grep -v "DEBUG" app.log

# -E 支持扩展正则表达式 (等同于 egrep)
grep -E "ERROR|WARN" app.log

# -n 显示行号，-C 2 打印匹配行的前后各 2 行上下文 (极度有助于排错！)
grep -n -C 2 "Exception" app.log
```

### 剑客二：`awk` (按列处理与统计)
`awk` 本质是一门编程语言，最擅长处理表格状的数据（按列分割）。
默认以空格为分隔符。
```bash
# 打印某命令输出的第 1 列和第 3 列
ps aux | awk '{print $1, $3}'

# 指定分隔符为 ':' (处理 /etc/passwd 非常好用)
awk -F: '{print $1}' /etc/passwd

# 高级用法：模拟 Nginx 日志统计，按第 1 列(IP)聚合计数，类似 SQL 的 GROUP BY
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -n 10
# (这段管道符命令会在后面的实验中详细拆解)
```

### 剑客三：`sed` (流编辑器 - 修改文本)
非交互式的修改文件内容。
```bash
# 替换内容（仅输出，不修改原文件）
sed 's/old_text/new_text/g' config.yml

# -i 直接修改原文件 (危险操作，建议先备份！)
sed -i 's/enabled=false/enabled=true/g' config.ini

# 删除第 10 到 20 行
sed -i '10,20d' file.txt
```

### `sort` & `uniq`
常常和三剑客配合使用。
```bash
# sort -n 按数字排序, -r 降序
# uniq 去重 (注意：uniq 只能去重相邻的重复行，所以必须先 sort！)
# uniq -c 会在旁边打印出重复的次数

# 获取一个文件中有多少不同的 IP 及其出现次数：
sort ip_list.txt | uniq -c | sort -nr
```
