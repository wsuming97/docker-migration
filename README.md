# sumingdk - Docker 通用迁移工具

一键备份、传输、还原你的 Docker 服务到新服务器。

## ✨ 功能

- 🔍 **自动检测** — 扫描所有 Docker Compose 项目和独立容器
- 📦 **全量打包** — 支持 Bind Mount（tar 直接打包）和 Named Volume（busybox 容器打包）
- 🗃️ **数据库导出** — 自动识别 PostgreSQL / MySQL / MariaDB / MongoDB / Redis，支持原生导出和文件级备份
- 🔄 **反向生成 Compose** — 独立容器自动生成 `docker-compose.yml`
- 📡 **多种传输** — 支持 scp / rsync（断点续传）/ tar+ssh 管道（不落盘）
- ✅ **迁移验证** — 还原后自动检查容器状态和端口可达性
- 🎯 **交互选择** — 列出所有服务，选择要迁移的
- 🚫 **排除列表** — `--exclude` 跳过不需要迁移的容器
- 📝 **完整日志** — 全程记录操作日志

## 🚀 快速开始

### 三步迁移

```text
旧 VPS                          新 VPS
┌──────────────┐    传输    ┌──────────────┐
│  backup.sh   │ ───────► │  restore.sh  │
│  备份打包     │  transfer │  还原验证     │
└──────────────┘           └──────────────┘
```

**第 1 步：旧 VPS 上备份**

```bash
# 下载脚本
curl -sLO https://raw.githubusercontent.com/wsuming97/sumingdk/main/backup.sh

# 交互模式（选择要迁移的服务）
bash backup.sh

# 或全部备份
bash backup.sh --all

# 排除不需要的容器
bash backup.sh --all --exclude komari,watchtower
```

**第 2 步：传输到新 VPS**

```bash
curl -sLO https://raw.githubusercontent.com/wsuming97/sumingdk/main/transfer.sh

# rsync 传输（默认，支持断点续传）
bash transfer.sh /tmp/sumingdk-backup-xxx.tar.gz 新IP

# 指定 SSH 端口
bash transfer.sh /tmp/sumingdk-backup-xxx.tar.gz 新IP --port 55520

# 用 scp
bash transfer.sh /tmp/sumingdk-backup-xxx.tar.gz 新IP --method scp
```

**第 3 步：新 VPS 上还原**

```bash
curl -sLO https://raw.githubusercontent.com/wsuming97/sumingdk/main/restore.sh

bash restore.sh /tmp/sumingdk-backup-xxx.tar.gz
```

## 📖 详细参数

### backup.sh

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--all` | 备份所有服务（跳过交互） | 交互模式 |
| `--exclude a,b` | 排除指定容器/项目 | 无 |
| `--raw` | 数据库用文件级备份 | 原生导出 |
| `--stop` | 备份前停止容器 | 不停止 |
| `--output /path` | 输出目录 | /tmp |

### transfer.sh

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--method rsync\|scp\|pipe` | 传输方式 | rsync |
| `--port PORT` | SSH 端口 | 22 |
| `--user USER` | SSH 用户名 | root |
| `--no-verify` | 跳过 MD5 校验 | 启用校验 |

### restore.sh

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--skip-docker` | 跳过 Docker 安装 | 自动安装 |
| `--skip-verify` | 跳过迁移验证 | 自动验证 |

## 🗃️ 数据库备份方式

| 数据库 | 原生导出（默认） | 文件级备份（`--raw`） |
|--------|-----------------|---------------------|
| PostgreSQL | `pg_dumpall` | 直接打包 data 目录 |
| MySQL | `mysqldump --all-databases` | 直接打包 data 目录 |
| MariaDB | `mariadb-dump --all-databases` | 直接打包 data 目录 |
| MongoDB | `mongodump --archive` | 直接打包 data 目录 |
| Redis | `BGSAVE` + 打包 data 目录 | 直接打包 data 目录 |

> **原生导出**：跨版本兼容，数据一致性好（推荐）
> **文件级备份**：速度快，但要求新旧服务器数据库版本一致

## 📁 备份目录结构

```
sumingdk-backup-时间戳/
├── manifest.json              # 备份清单
├── backup.log                 # 备份日志
├── compose/                   # Compose 项目
│   └── 项目名/
│       ├── project.tar.gz     # 项目目录打包
│       └── databases/         # 数据库导出
│           └── 容器名_类型.sql
└── standalone/                # 独立容器
    └── 容器名/
        ├── docker-compose.yml # 自动生成的 compose
        ├── bind_mount_N.tar.gz
        └── volume_名称.tar.gz
```

## ⚙️ 系统要求

- Linux (Debian/Ubuntu/CentOS)
- root 权限
- Docker 已安装（旧 VPS）
- Docker 会自动安装（新 VPS）

## 📄 许可

MIT
