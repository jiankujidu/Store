# 1Panel 飞牛 NAS 应用

> 1Panel 官方服务器运维面板（V2 版本）· 一站式管理网站、数据库、Docker、计划任务与 AI 智能体

[![Platform](https://img.shields.io/badge/platform-FNOS-blue)](https://www.fnnas.com/)
[![Version](https://img.shields.io/badge/app-1.0.5-green)](https://1panel.cn)
[![Upstream](https://img.shields.io/badge/1Panel-v2.5.1-orange)](https://github.com/1Panel-dev/1Panel)

## 应用简介

1Panel 是一款现代化、开源的 Linux 服务器运维管理面板，同时也是轻量级的 AI 管理平台。
本应用通过 Docker 部署官方 1Panel V2 版本，在飞牛 fnOS 上提供完整的面板能力。

## 功能特性

### 🐳 容器与网站
- 可视化 Docker 容器 / 镜像 / 卷管理
- 一键建站：WordPress、Halo、Typecho 等
- 域名绑定与 SSL 证书自动续期

### 🗄️ 数据库与应用
- MySQL、PostgreSQL、MongoDB 数据库管理
- 应用商店一键安装、升级、回滚
- 计划任务（cron）可视化配置

### 🤖 AI 与工具
- AI 智能体与本地大模型管理
- 主机监控、日志审计、文件管理
- 备份与还原、S3 异地备份

### 🔁 开机自启
- 容器配置 `restart: always`，NAS 重启后自动拉起，无需手动干预
- 数据持久化在应用数据目录（`var/opt`），重启不丢配置

### ⬆️ 应用内版本升级
- 1Panel 官方发布新版本后，在「应用设置 → 配置」里改版本号即可升级
- 自动拉取新镜像并重建容器，**无需卸载重装**，数据完整保留

## 安装说明

### 前置条件
飞牛系统中需已安装并启动 **Docker** 应用（1Panel 需要通过 `/var/run/docker.sock`
管理本机容器）。

### 安装步骤
1. 在飞牛 fnOS「应用中心」中搜索 **1Panel**，点击安装。
2. 按向导填写配置：
   - **面板访问端口**：默认 `10086`
   - **安全入口路径**：默认 `entrance`
   - **管理员用户名 / 密码**：默认用户名 `admin`，密码自行设置
   - **1Panel 版本**：默认 `v2.5.1`（官方当前最新）
3. 安装完成后，在桌面点击 1Panel 图标即可打开面板。

### 访问地址

```
http://<NAS地址>:<端口>/<安全入口路径>
```

例如：`http://192.168.1.10:10086/entrance`

> 未拼接安全入口路径直接访问根路径会被 1Panel 拒绝，这是官方安全机制。

### 诊断工具（登录不进去时用）

如果按向导设置后仍无法登录，用下面的命令**一条搞定**——它会打印数据库里的真实状态，
并在不一致时自动改写：

```bash
# 在飞牛终端 / SSH 中执行（应用目录按实际卷号调整）
bash /vol1/@appcenter/1panel/docker/diagnose.sh
```

输出会明确告诉你：数据库里的用户名到底是什么、密码密文能否解密成你设置的密码。
应用自身的配置日志在：

```bash
docker exec 1panel cat /opt/1panel/fnos-config.log
```

### 应用商店版本列表为空时

若「应用商店 → 安装」弹窗里的「版本」显示“无数据”，可手动补回版本数据：

```bash
docker exec 1panel python3 /opt/1panel/repair_app_store.py
```

脚本只读取容器内已有的应用商店清单，不需要外网，重复执行安全。
1.0.5 起，安装 / 升级 / 状态检查都会自动调用该修复。

### 管理员账号与密码
安装向导要求自行设置管理员用户名（3-30 位字母/数字/下划线）与密码，密码规则与 1Panel 官方一致：
**8-30 位、不含空格、且至少包含「数字 / 字母 / 特殊字符」中的两类**。

安装后可用该账号密码登录面板。若日后需要重置：

```bash
# 查看当前用户名
docker exec 1panel 1pctl user-info

# 修改密码（交互式）
docker exec -it 1panel 1pctl update password
```

> 提示：1Panel 面板内的「个人设置」与「安全设置 → 安全入口」均可自行修改，
> 应用不会把你自己的改动改回去。

### 关于安全入口
1Panel 面板带「安全入口」机制，访问时必须带上安装向导里设置的路径
（例如 `http://192.168.1.10:10086/cmilove`），直接访问根路径会被拒绝。
桌面图标已自动带上该路径。

> 安全入口也可以在面板里自行修改（设置 → 安全 → 安全入口），修改后立即生效，
> 应用不会把它改回去。

## 升级 1Panel 版本

### 版本自动识别（默认）

本应用默认使用 `latest` 镜像标签，**自动跟随 1Panel 官方最新版**：

- 官方发布新版本后，镜像仓库会重建并推送 `latest` 标签
- Docker Compose 规范规定：`latest` 标签即使在默认拉取策略下也总是会被拉取
- 因此在飞牛应用中心重启本应用（或在配置页保存一次），即可升级到官方最新版
- **不需要手填版本号，也不会遗漏新版本**

需要固定在某个版本时，在「应用中心 → 1Panel → 设置 → 配置」里把版本改成
`v2.5.1` 这样的具体版本号即可，之后一直停留在该版本。

### 查看当前可用版本

1Panel 官网 https://1panel.cn 或 GitHub Releases
（https://github.com/1Panel-dev/1Panel/releases）会列出最新版本号。

**方式一：在应用设置里升级（推荐，无需重装）**

1. 打开飞牛「应用中心 → 1Panel → 设置 → 配置」
2. 把「1Panel 版本（镜像标签）」改成目标版本号，例如 `v2.5.2`
3. 保存。应用会自动拉取新镜像并重建容器，约需 1-2 分钟
4. 升级完成后用原地址与原密码访问即可，数据完整保留

> 端口、安全入口、管理员账号密码在改版本时会自动沿用当前值，无需重填。

**方式二：在 1Panel 面板里升级**

1Panel 面板自带「版本升级」功能（面板 → 面板设置 → 版本升级），
由官方完成下载与替换。注意：这种方式升级的是容器内的程序，
若之后重建了容器，程序会回到镜像内的版本，需要用方式一固化。

**查看当前可用版本**
1Panel 官网 https://1panel.cn 或 GitHub Releases
（https://github.com/1Panel-dev/1Panel/releases）会列出最新版本号。

## 注意事项

- 1Panel 会挂载宿主机 `/var/run/docker.sock`，具备管理本机全部容器的能力，
  请仅授予可信用户访问。
- 面板端口请勿直接映射到公网，局域网内使用并妥善保管管理员密码。
- 升级应用时，端口 / 安全入口 / 管理员账号密码 / 1Panel 版本号会自动保留，无需重新填写。

## 卸载说明

卸载时会弹出选项：

- **保留数据**（默认）：面板数据（账号密码、站点配置、数据库连接信息等）保留在
  `var/opt`，重新安装后可继续使用原有账号与配置
- **清除数据**：彻底删除 `var/opt` 下的全部面板数据，不可恢复

无论选哪个，容器都会被停止并删除。

## 目录结构

```
1panel/
├── app/
│   ├── docker/
│   │   ├── docker-compose.yaml   # 容器编排（含 restart: always）
│   │   ├── 1panel.env            # 安装向导生成的运行配置
│   │   ├── configure.sh          # 容器内配置脚本（写入安全入口与账号）
│   │   └── repair_app_store.py   # 应用商店版本数据本地修复
│   └── ui/
│       ├── config                # 桌面入口（端口 + 安全入口路径）
│       └── images/               # 1Panel 官方图标
├── cmd/
│   ├── main                      # start / stop / status
│   ├── install_callback          # 生成 1panel.env 并校验向导输入
│   ├── config_callback           # 应用设置变更：写配置并重建容器（含版本升级）
│   ├── upgrade_callback          # 升级时恢复用户配置
│   └── uninstall_callback        # 清理容器
├── config/
│   ├── privilege
│   └── resource                  # docker-project 资源声明
├── wizard/
│   ├── install                   # 安装向导
│   └── config                    # 应用设置页（端口/入口/账号/版本）
├── manifest
├── ICON.PNG
└── ICON_256.PNG
```

## 相关链接

- 1Panel 官网：https://1panel.cn
- 1Panel 文档：https://1panel.cn/docs/v2/
- 1Panel 源码：https://github.com/1Panel-dev/1Panel
- 飞牛应用开放平台：https://developer.fnnas.com

## 致谢

- [1Panel](https://github.com/1Panel-dev/1Panel) —— 开源服务器运维面板
- [飞牛 fnOS](https://www.fnnas.com/) —— 飞牛私有云
