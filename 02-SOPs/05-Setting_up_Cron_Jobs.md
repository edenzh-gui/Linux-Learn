# SOP 05: 定时任务 (Cron Jobs) 的安全配置规范

业务常有定时清理日志、定时备份数据库的需求。`cron` 是 Linux 中最古老也是最可靠的定时任务工具。
但在生产环境中，直接 `crontab -e` 敲两行命令往往会埋下巨大的坑（比如环境变量丢失、脚本重叠执行导致内存爆满）。

---

## 1. Cron 表达式速查表
编辑当前用户的定时任务：
```bash
crontab -e
```
格式：`分钟 小时 日 月 星期 命令`

```text
* * * * *        # 每分钟执行一次
0 * * * *        # 每小时的第 0 分钟执行 (即整点)
0 2 * * *        # 每天凌晨 2 点整执行
*/5 * * * *      # 每 5 分钟执行一次
0 3 * * 1        # 每周一凌晨 3 点执行
```

## 2. 生产环境配置的“四大军规”

### 军规 1：必须写绝对路径
Cron 运行时的环境变量极少，它不知道 `python3` 或 `node` 在哪里。
**错误：** `0 2 * * * python3 backup.py`
**正确：** `0 2 * * * /usr/bin/python3 /opt/scripts/backup.py`

### 军规 2：必须重定向日志输出
如果不重定向输出，Cron 会尝试把命令输出当作邮件发给当前用户，久而久之会把 `/var/mail` 塞满，或者你根本找不到报错信息。
**正确做法：** 将标准输出和错误输出都追加到一个日志文件中。
```text
0 2 * * * /usr/bin/python3 /opt/scripts/backup.py >> /var/log/my_backup.log 2>&1
```
*(解释：`>>` 表示追加，`2>&1` 表示把标准错误流 2 重定向到标准输出流 1 里)*

### 军规 3：防止任务重叠 (Flock)
假设一个备份脚本需要运行 10 分钟，但你设置了每 5 分钟跑一次。结果就是服务器上很快会堆积成百上千个并发的备份脚本，最终耗尽内存导致死机！
**正确做法：** 使用 `flock` 命令加文件锁。如果上一个任务还没跑完，下一个任务就会直接跳过或等待。
```text
# 使用 /tmp/backup.lock 作为锁文件，-n 表示如果被锁住就直接退出不等待
*/5 * * * * /usr/bin/flock -n /tmp/backup.lock /usr/bin/bash /opt/scripts/sync.sh >> /var/log/sync.log 2>&1
```

### 军规 4：加载必要的环境变量
如果你的脚本强依赖系统环境变量（比如一些通过 `/etc/profile` 设置的秘钥），可以在 Cron 命令前强制 `source`。
```text
0 2 * * * . /etc/profile; /usr/bin/python3 /opt/scripts/task.py
```
*(注意：这里是 `. /etc/profile`，`.` 是 `source` 的简写)*

## 3. 完整工业级示例

结合四大军规，一个完美的 Cron 配置应该是这样的：
```bash
# 每天凌晨 3:30 执行数据库备份脚本，使用 bash 执行，加文件锁防重叠，输出记录到专门的日志文件
30 3 * * * /usr/bin/flock -n /tmp/db_backup.lock /usr/bin/bash /data/scripts/db_backup.sh >> /var/log/cron/db_backup_$(date +\%Y\%m\%d).log 2>&1
```
*(注意：在 crontab 中直接使用 `date` 命令里的 `%` 需要用反斜杠 `\` 转义！)*
