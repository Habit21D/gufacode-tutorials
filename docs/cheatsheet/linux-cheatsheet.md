# Linux 命令速查表（中文完整版）

> 收藏本页，Linux 命令行操作一查就懂。系统学习 → [古法编程 · Linux 命令行基础](https://www.gufacode.com/linux/index.html)

Linux 命令行是每个开发者、运维、后端工程师的必备技能。本速查表按场景整理最高频的命令。

---

## 一、文件与目录

| 命令 | 说明 |
|------|------|
| `ls -lah` | 列出文件（长格式、隐藏、易读大小） |
| `cd -` | 回到上一个目录 |
| `pwd` | 显示当前路径 |
| `mkdir -p a/b/c` | 递归创建目录 |
| `cp -r src dst` | 递归复制目录 |
| `mv a b` | 移动/重命名 |
| `rm -rf dir` | 强制递归删除（危险） |
| `ln -s target link` | 创建软链接 |
| `find . -name "*.log"` | 按名查找文件 |
| `find . -type f -mtime -7` | 查找 7 天内修改的文件 |

> ⚠️ `rm -rf` 无法撤销，执行前反复确认路径。

## 二、查看与编辑内容

| 命令 | 说明 |
|------|------|
| `cat file` | 输出文件全部内容 |
| `less file` | 分页查看（q 退出） |
| `head -n 20 file` | 前 20 行 |
| `tail -n 20 file` | 后 20 行 |
| `tail -f file` | 实时跟踪日志 |
| `grep "关键词" file` | 搜索文本 |
| `grep -rn "关键词" .` | 递归搜索并显示行号 |
| `wc -l file` | 统计行数 |

## 三、权限管理

| 命令 | 说明 |
|------|------|
| `chmod 755 file` | 设置权限（rwxr-xr-x） |
| `chmod +x script.sh` | 添加可执行权限 |
| `chown user:group file` | 改变所有者 |
| `sudo command` | 以管理员运行 |

**权限数字对照**：`r=4 w=2 x=1`，如 `755 = rwx(7) r-x(5) r-x(5)`

## 四、进程与系统

| 命令 | 说明 |
|------|------|
| `ps aux` | 查看所有进程 |
| `top` / `htop` | 实时进程监控 |
| `kill -9 <pid>` | 强制结束进程 |
| `pkill <name>` | 按名结束进程 |
| `df -h` | 查看磁盘占用 |
| `du -sh dir` | 查看目录大小 |
| `free -h` | 查看内存 |
| `uname -a` | 系统信息 |

## 五、网络

| 命令 | 说明 |
|------|------|
| `curl -O <url>` | 下载文件 |
| `curl -X POST -d 'data' <url>` | 发送 POST 请求 |
| `wget <url>` | 下载文件 |
| `ping host` | 测试连通性 |
| `netstat -tlnp` | 查看监听端口 |
| `ss -tlnp` | 查看端口（新工具） |
| `ssh user@host` | 远程登录 |
| `scp file user@host:/path` | 远程复制文件 |

## 六、管道与重定向

| 语法 | 说明 |
|------|------|
| `cmd1 | cmd2` | 管道，前者输出作后者输入 |
| `cmd > file` | 输出覆盖写入文件 |
| `cmd >> file` | 输出追加到文件 |
| `cmd 2> err.log` | 错误输出重定向 |
| `cmd &> all.log` | 标准+错误一起重定向 |

---

## 常用组合速查

**找占用空间最大的文件**：`du -ah . | sort -rh | head -20`

**统计某端口连接数**：`ss -tn | grep :80 | wc -l`

**批量重命名 .txt 为 .md**：`for f in *.txt; do mv "$f" "${f%.txt}.md"; done`

**查看进程占用的端口**：`lsof -i :8080`

---

📖 **想系统掌握 Shell 脚本、管道、权限模型与常见运维场景？**

👉 [**古法编程 · Linux 命令行基础教程**](https://www.gufacode.com/linux/index.html)（10 章，含详细名词解释，完全免费）

更多免费中文编程教程 → [www.gufacode.com](https://www.gufacode.com)
