# 附录 B：工具命令速查表

> 本附录整理了氛围编程常用工具的核心命令，方便快速查阅。

---

## B.1 Claude Code 命令

### 基础命令

| 命令 | 说明 |
|:---|:---|
| `claude` | 启动 Claude Code |
| `claude "提示词"` | 直接执行单次任务 |
| `claude -c` | 继续上次对话 |
| `claude -r` | 从最近的对话恢复 |

### 会话中命令

| 命令 | 说明 |
|:---|:---|
| `/help` | 显示帮助信息 |
| `/clear` | 清除当前对话 |
| `/compact` | 压缩对话历史 |
| `/cost` | 显示 token 使用量 |
| `/doctor` | 诊断配置问题 |

### 常用快捷键

| 快捷键 | 说明 |
|:---|:---|
| `Ctrl+C` | 中断当前操作 |
| `Ctrl+D` | 退出 Claude Code |
| `↑` / `↓` | 浏览历史输入 |
| `Tab` | 自动补全 |

---

## B.2 Cursor 快捷键

### 核心快捷键

| 快捷键 | 说明 |
|:---|:---|
| `Ctrl+K` | 内联编辑（选中代码后） |
| `Ctrl+L` | 打开 AI 聊天面板 |
| `Ctrl+I` | 打开 Composer |
| `Ctrl+Shift+I` | 打开 Agent 模式 |

### 聊天面板操作

| 快捷键 | 说明 |
|:---|:---|
| `@file` | 引用文件 |
| `@folder` | 引用文件夹 |
| `@code` | 引用代码片段 |
| `@web` | 搜索网络 |
| `@docs` | 搜索文档 |

### 代码操作

| 快捷键 | 说明 |
|:---|:---|
| `Tab` | 接受 AI 建议 |
| `Esc` | 拒绝 AI 建议 |
| `Ctrl+→` | 部分接受建议 |

---

## B.3 Git 常用命令

### 基础操作

| 命令 | 说明 |
|:---|:---|
| `git init` | 初始化仓库 |
| `git clone <url>` | 克隆仓库 |
| `git status` | 查看状态 |
| `git add .` | 暂存所有更改 |
| `git commit -m "消息"` | 提交更改 |

### 分支操作

| 命令 | 说明 |
|:---|:---|
| `git branch` | 查看分支 |
| `git branch <name>` | 创建分支 |
| `git checkout <name>` | 切换分支 |
| `git merge <name>` | 合并分支 |

### 远程操作

| 命令 | 说明 |
|:---|:---|
| `git push` | 推送到远程 |
| `git pull` | 拉取更新 |
| `git fetch` | 获取远程信息 |

---

## B.4 Node.js / npm 命令

### 项目管理

| 命令 | 说明 |
|:---|:---|
| `npm init -y` | 初始化项目 |
| `npm install` | 安装依赖 |
| `npm install <包名>` | 安装指定包 |
| `npm uninstall <包名>` | 卸载包 |

### 运行脚本

| 命令 | 说明 |
|:---|:---|
| `npm start` | 启动项目 |
| `npm run dev` | 开发模式 |
| `npm run build` | 构建项目 |
| `npm test` | 运行测试 |

---

## B.5 Python 命令

### 环境管理

| 命令 | 说明 |
|:---|:---|
| `python -m venv venv` | 创建虚拟环境 |
| `source venv/bin/activate` | 激活环境 (Linux/Mac) |
| `venv\Scripts\activate` | 激活环境 (Windows) |
| `deactivate` | 退出虚拟环境 |

### 包管理

| 命令 | 说明 |
|:---|:---|
| `pip install <包名>` | 安装包 |
| `pip install -r requirements.txt` | 安装依赖 |
| `pip freeze > requirements.txt` | 导出依赖 |
| `pip list` | 查看已安装包 |

### 运行脚本

| 命令 | 说明 |
|:---|:---|
| `python script.py` | 运行脚本 |
| `python -m flask run` | 运行 Flask |
| `python manage.py runserver` | 运行 Django |

---

## B.6 Docker 命令

### 镜像操作

| 命令 | 说明 |
|:---|:---|
| `docker build -t <名称> .` | 构建镜像 |
| `docker images` | 查看镜像 |
| `docker pull <镜像>` | 拉取镜像 |
| `docker rmi <镜像>` | 删除镜像 |

### 容器操作

| 命令 | 说明 |
|:---|:---|
| `docker run <镜像>` | 运行容器 |
| `docker ps` | 查看运行中容器 |
| `docker stop <容器>` | 停止容器 |
| `docker rm <容器>` | 删除容器 |

### Docker Compose

| 命令 | 说明 |
|:---|:---|
| `docker-compose up` | 启动服务 |
| `docker-compose down` | 停止服务 |
| `docker-compose logs` | 查看日志 |

---

## B.7 终端实用命令

### 文件操作

| 命令 | 说明 |
|:---|:---|
| `ls` / `dir` | 列出文件 |
| `cd <目录>` | 切换目录 |
| `mkdir <目录>` | 创建目录 |
| `rm <文件>` | 删除文件 |
| `cp <源> <目标>` | 复制文件 |
| `mv <源> <目标>` | 移动/重命名 |

### 查看内容

| 命令 | 说明 |
|:---|:---|
| `cat <文件>` | 查看文件内容 |
| `head <文件>` | 查看开头 |
| `tail <文件>` | 查看结尾 |
| `grep <关键词> <文件>` | 搜索内容 |

---

[← 附录 A：常用提示词速查表](./appendix-a.md) | [附录 C：推荐资源列表 →](./appendix-c.md)
