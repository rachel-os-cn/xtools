# XTools

跨平台桌面媒体下载工具 —— 一个应用覆盖 **微信公众号 / 微信视频号 / 抖音 / 快手 / 小红书 / B 站** 的解析与下载，附带视频转码、RSS 订阅输出、代理池与多账号池管理。

- 技术栈：Python (Flask + pywebview) + 原生 JS 前端（无构建步骤）
- 平台：Windows / macOS (Apple Silicon & Intel) / Linux (x86-64)
- 协议：[MIT](LICENSE)

## 功能特性

| 分类 | 能力 |
|---|---|
| 微信公众号 | 扫码登录、公众号搜索/收藏管理、文章列表抓取、文章离线化（HTML + 图片/视频 + Markdown/PDF）、下载历史 |
| 微信视频号 | 在线解析下载、关注列表批量采集（页面注入 + 本地 MITM 代理静默截获凭证）、历史/收藏管理 |
| 抖音 | 链接解析、用户主页批量下载、推荐流/喜欢/合集、纯 Python a_bogus 签名（无 JS 引擎依赖） |
| 快手 | 作品解析下载、用户主页抓取、扫码登录 |
| 小红书 | 视频与图文下载、短链解析、笔记管理 |
| B 站 | 视频解析下载（DASH 音视频 FFmpeg 合并）、弹幕转 ASS/SRT、WBI 签名 |
| 通用 | 视频转码/压缩队列（FFmpeg）、代理池智能轮换（故障转移 + 冷却）、微信读书多账号池（自动续期/保活）、RSS 2.0 订阅输出、客户端自动更新检测 |

## 下载与安装

从 [GitHub Releases](https://github.com/rachel-os-cn/xtools/releases) 下载对应平台的安装包：

| 平台 | Full 版（内置 Chromium） | Lite 版（使用系统浏览器） |
|---|---|---|
| Windows | `XTools_Windows_Full.zip` | `XTools_Windows_Lite.zip` |
| macOS (Apple Silicon) | `XTools_macOS_ARM64_Full.dmg` | `XTools_macOS_ARM64_Lite.dmg` |
| macOS (Intel) | `XTools_macOS_x86-64_Full.dmg` | `XTools_macOS_x86-64_Lite.dmg` |
| Linux (x86-64) | `XTools_Linux_x86-64_Full.tar.gz` | `XTools_Linux_x86-64_Lite.tar.gz` |

- **Full 版**：内置 Playwright Chromium，开箱即用（体积较大）
- **Lite 版**：不内置浏览器，扫码登录等浏览器自动化功能复用系统 Chrome/Edge（体积更小）

解压/安装后直接运行即可，无需安装 Python。

## 从源码运行

```bash
# 一键启动（自动创建 venv312、安装依赖；默认系统浏览器模式）
python start.py

# 桌面窗口模式（pywebview 原生窗口）
python start.py --desktop

# 额外下载 Playwright Chromium 到项目内 ms-playwright/
python start.py --with-chromium
```

或直接启动 Flask 服务（默认端口 5200，浏览器访问 `http://127.0.0.1:5200`）：

```bash
python app.py --port 5200
```

## 项目结构

```
├── main.py               # 桌面端启动器（pywebview 窗口 + WebView2 检测 + 端口管理）
├── app.py                # Flask 应用本体（18 个蓝图）+ 浏览器模式入口
├── start.py              # 引导启动器（自动建 venv、装依赖、选模式）
├── app_mp.py             # 公众号 + RSS 独立服务端（Docker 部署用，mp-only 模式）
├── XTools.spec           # PyInstaller 打包配置（Full/Lite 由环境变量切换）
├── build.bat             # Windows 本地一键构建脚本（Full + Lite → release/*.zip）
├── frontend/             # 原生 JS SPA（Hash 路由，无构建步骤）
│   ├── index.html
│   └── js/               # router / api / app + components/{douyin,kuaishou,xhs,bili}
├── backend/              # 后端模块
│   ├── config.py         # 全局配置、路径管理、代理池调度
│   ├── auth.py           # 微信读书扫码登录协议
│   ├── accounts.py       # 公众号搜索/收藏/管理
│   ├── articles.py       # 文章列表与下载任务
│   ├── downloader.py     # 公众号文章离线化核心
│   ├── weread_signer.py  # 微信读书加签算法（纯 Python）
│   ├── weread_browser.py # 多账号浏览器保活
│   ├── account_pool.py   # 微信读书账号池（轮换/续期/保活）
│   ├── channels.py       # 微信视频号解析下载
│   ├── mitm_proxy.py     # MITM 拦截代理（自签 CA + 页面注入）
│   ├── proxy_worker.py   # 独立 mitmproxy 子进程
│   ├── douyin*.py        # 抖音（下载/登录/a_bogus 签名/msToken）
│   ├── kuaishou*.py      # 快手（下载/登录）
│   ├── xiaohongshu*.py   # 小红书（下载/登录）
│   ├── bilibili*.py      # B 站（下载/登录/WBI 签名）
│   ├── transcode.py      # FFmpeg 转码队列
│   ├── rss_feed.py       # RSS 2.0 订阅输出
│   ├── rss_scheduler.py  # 定时抓取已订阅公众号
│   └── updater.py        # 版本检查与更新（源：rachel-os-cn/xtools）
├── mac/                  # macOS 微信 PC 客户端 UI 自动化（AppleScript + Vision OCR）
├── windows/              # Windows 微信 PC 客户端 UI 自动化（纯 Win32 API）
├── injection_scripts/    # 视频号页面注入脚本（事件总线/下载组件/批量采集）
├── scripts/              # 构建与辅助脚本（upx_optimize / verify_macos_bundle 等）
├── deploy/               # Docker 部署（公众号 + RSS 服务端）
├── docs/                 # 架构文档、学习路径、设计文档、架构图
└── tests/                # pytest 测试（13 个文件）
```


## 常用环境变量

| 变量 | 说明 |
|---|---|
| `XTools_BUNDLE_BROWSER` | `0` = 构建 Lite 版（不内置 Chromium） |
| `XTools_TARGET_ARCH` | macOS 目标架构：`arm64` / `x86_64` |
| `PLAYWRIGHT_BROWSERS_PATH` | Playwright 浏览器目录（默认项目内 `ms-playwright/`） |
| `DOWNLOAD_DIR` | 下载输出目录 |
| `DB_TYPE` / `DB_HOST` / `DB_NAME` 等 | 持久化后端（默认 SQLite，可选 MySQL） |
| `RSS_BASE_URL` / `RSS_TOKEN` | RSS 订阅端点对外地址与访问令牌 |
| `ADMIN_PASSWORD` | 管理密码 |

## 常见问题

- **macOS 提示"无法验证开发者"**：未做公证签名，首次打开请右键 → 打开。
- **Windows 白屏/启动失败**：查看 exe 同目录 `XTools.log`；若提示缺少 WebView2 Runtime，程序会弹窗一键安装（内置 Evergreen Bootstrapper），也可选择降级为浏览器模式。
- **Lite 版扫码登录不可用**：Lite 版依赖系统 Chrome/Edge，请确保已安装。
- **更新检测**：客户端从公开镜像仓库 `rachel-os-cn/xtools` 的 Releases 检查新版本并下载对应平台/架构/Full-Lite 的包。

## 许可

[MIT License](LICENSE) © 2026 xuyi
