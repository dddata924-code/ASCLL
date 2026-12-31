# scoop

dddata924-code 的 Scoop bucket —— 按分类存放常用应用清单，所有 hash 基于官方最新版实算/官方校验和核对。

## 安装本 bucket

```powershell
scoop bucket add scoop https://github.com/dddata924-code/ASCLL
```

## 目录分类

清单按功能分在 `bucket/` 的子目录里（Scoop 递归扫描，分类不影响安装）：

| 分类 | 目录 | 内容 |
|---|---|---|
| AI 工具 | `bucket/ai/` | alma、bambao、magpie-ai、astrbot-desktop、strata |
| 游戏工具 | `bucket/game/` | Steam 挂卡、战地6 匹配区域锁定、UsbEAm 游戏下载助手/启动器 |
| 网络加速 | `bucket/network/` | Steamcommunity 302、UsbEAm Hosts Editor |
| 工具 | `bucket/tools/` | FlyEnv、UsbEAm Download Manager、z-switch、zcode-switch |

## 应用列表

### AI 工具

| 包名 | 版本 | 架构 | 说明 |
|---|---|---|---|
| `alma` | 0.4.2950 | x64 | Alma —— herdr 图形界面与 AI 工作台（跟踪 yetone/alma-releases） |
| `bambao` | 0.52.14 | x64 | Bambao —— 个人 AI Agent 桌面端；通过 Scoop 将服务端数据放在安装目录的 `data` 路径并持久化更新 |
| `astrbot-desktop` | 4.29.4 | x64 + arm64 | AstrBot 桌面版 —— 本地一键运行的聊天机器人框架，含 ChatUI 与插件生态（跟踪 AstrBotDevs/AstrBot-desktop） |
| `magpie-ai` | 0.1.3403 | x64 + arm64 | Magpie —— 面向 AI 编码代理的统一模型/供应商/网关管理器（跟踪 yetone/magpie 最新发布） |
| `strata` | 0.2.29 | x64 | Strata —— 本地 AI 桌面应用，支持本机模型、聊天、编码代理与 OpenAI 兼容 API（跟踪 Niko1221/Strata） |

### 游戏工具

| 包名 | 版本 | 架构 | 说明 |
|---|---|---|---|
| `bf6-region-lock` | 1.2 | x64 | 战地6 匹配区域锁定工具 —— 锁定匹配区域降低延迟（羽翼城 Dogfight360） |
| `steam-card-farmer` | 2.0.6 | x64 + arm64 | Steam 挂卡助手 —— 自动挂机掉卡（羽翼城 Dogfight360） |
| `usbeam-game-downloader` | 261007 | x64 + arm64 | UsbEAm 游戏下载助手 —— 加速各大平台游戏下载（羽翼城 Dogfight360） |
| `usbeam-launcher` | 1.0.12 | x64 | UsbEAm Launcher —— 多平台游戏启动器/加速配置工具（羽翼城 Dogfight360） |

### 网络加速

| 包名 | 版本 | 架构 | 说明 |
|---|---|---|---|
| `steamcommunity302` | 15.0.9 | x64 + arm64 | Steam 社区/商店/创意工坊 反代加速工具（羽翼城 Dogfight360） |
| `usbeam-hosts-editor` | 5.0.1 | x64 | UsbEAm Hosts Editor —— 多平台 hosts 修改/反代加速工具（羽翼城 Dogfight360） |

### 工具

| 包名 | 版本 | 架构 | 说明 |
|---|---|---|---|
| `flyenv` | 4.21.0 | x64 | FlyEnv —— 一体化全栈开发环境管理器（Apache/Nginx/PHP/MySQL/MariaDB/PostgreSQL/MongoDB/Redis/Node/Python/Go/Java/Ollama 等），XAMPP/phpStudy 的开源替代（跟踪 xpf0000/FlyEnv） |
| `zcode-switch` | 1.7.1 | x64 | Z·SWITCH —— 多个 ZCode 账号一键切换，内联显示套餐额度与重置时间、活动领取、加密导入导出（跟踪 pjpv/zcode-switch） |
| `z-switch` | 0.5.0 | x64 | Claude Code / Codex / Grok 桌面供应商一键切换器 —— API 中转站与官方账号一键切换、本地代理热切换、测速与真实流式体检（跟踪 ZtestAi/z-switch） |
| `usbeam-download-manager` | 1.0.5 | x64 + arm64 | UsbEAm Download Manager —— 多线程下载管理器（羽翼城 Dogfight360） |

## 常用命令

```powershell
scoop search --bucket scoop          # 看本 bucket 有哪些应用
scoop info scoop/<app>               # 看清单详情
scoop install scoop/magpie-ai        # 安装
scoop update scoop/<app>             # 更新单个应用
scoop update *                       # 更新全部
scoop uninstall scoop/<app>          # 卸载
```

## 说明

- **分类目录**：Scoop 的 `search`/`info`/`install` 会递归扫描 bucket 目录，所以子目录分类不影响任何命令，`scoop install scoop/magpie-ai` 照常工作。
- **magpie-ai**：跟踪 [yetone/magpie](https://github.com/yetone/magpie) 的**最新发布**（latest channel），不是 stable 通道；清单带 `checkver`（github）+ `autoupdate`（hash 取自 `$baseurl/SHA256SUMS`）。首次安装会写入 `data/settings.json` 关闭应用内自动更新（避免与 Scoop 更新冲突），数据目录持久化到 `persist/data`。
- **astrbot-desktop**：装的是桌面版（`AstrBotDevs/AstrBot-desktop`），不是服务端框架本体（`AstrBotDevs/AstrBot`，那个只有 Docker/pip 和 dashboard 产物，没有 Windows 二进制）。用的是官方 `*_windows_{amd64,arm64}_portable.zip`（绿色版），不是 setup 安装器；安装时会自动去掉压缩包里的顶层目录，快捷方式指向 `AstrBot.exe`。运行时数据（配置、插件、日志）在 `%USERPROFILE%\.astrbot`，不随 Scoop 升级/卸载变动；便携版禁用了应用内自动更新，更新请用 `scoop update astrbot-desktop`。需要 Microsoft Edge WebView2 Runtime（Win10/11 一般已自带）。清单带 `checkver`（github）+ `autoupdate`（hash 取自 GitHub release 资产的 digest）。
- **strata**：安装 [Niko1221/Strata](https://github.com/Niko1221/Strata) 的 Windows x64 桌面版（0.2.29），直接解包官方 NSIS 安装器，不运行安装程序；保留 `host`、`control`、`harness`、`node` 资源，快捷方式及命令 `strata-desktop` 指向 `strata-desktop.exe`。需要 Microsoft Edge WebView2 Runtime，Node.js 已内置；引擎及模型由应用首次使用时另行下载。用户状态在 `%USERPROFILE%\.strata`，组件及桌面运行数据在 `%LOCALAPPDATA%\Strata`，均不随 Scoop 升级/卸载删除。桌面应用请用 `scoop update strata` 更新，不要使用应用内桌面更新器。清单带 GitHub `checkver` / `autoupdate`，SHA-256 已实算并核对官方 release asset digest。
- **Ego Lite（外部 bucket）**：由 [TakiGuan/scoop-bucket](https://github.com/TakiGuan/scoop-bucket) 维护 `ego-lite`，ASCLL 不镜像其清单或浏览器二进制。首次使用前请阅读 [Citro Labs 条款](https://lite.ego.app/terms)；外部清单仅支持 per-user 安装，不支持 `-g`。安装命令：`scoop bucket add ego-personal https://github.com/TakiGuan/scoop-bucket`，再运行 `scoop install ego-personal/ego-lite`。
- **z-switch vs zcode-switch**：两个名字很像但完全不同的工具，不要混淆。`z-switch`（ZtestAi/z-switch，现称 ZSwitch）切换的是 **Claude Code / Codex / Grok 的 API 供应商**；`zcode-switch`（pjpv/zcode-switch，界面显示 Z·SWITCH）切换的是 **ZCode 客户端的登录账号**，并显示套餐额度、领取活动票面。
- **flyenv**：NSIS setup.exe 两段解包（先解 setup 得 `$PLUGINSDIR/app-64.7z`，再解出应用本体），快捷方式指向 `FlyEnv.exe`。服务/模块数据目录 `FlyEnv-Data` 持久化在 `persist/flyenv/FlyEnv-Data`，安装时把机器级环境变量 `FLYENV_DATA_ROOT` 指过去（这是 FlyEnv 官方支持的数据目录覆盖方式），数据不随 Scoop 升级/卸载丢失；应用自身设置仍在 `%APPDATA%\FlyEnv`。注意：上游有过"release 资产重传但 latest.yml 未更新"的历史，`latest.yml` 里的 sha512 与当前资产对不上，所以 autoupdate 用 GitHub asset digest（`hash.mode: github`），不用 latest.yml。
- 其余应用版权归 [羽翼城 Dogfight360](https://www.dogfight360.com/blog/) 所有，本 bucket 仅做 Scoop 打包分发，不改动原始二进制。
- 部分工具（Steamcommunity 302、UsbEAm Hosts Editor、战地6 区域锁定）需**管理员权限**改 hosts / 装证书 / 改防火墙，Scoop 只装文件与快捷方式，权限提升请自行以管理员身份启动。

## 添加新应用

1. 选好分类目录（`bucket/ai|game|network|tools/`，也可新建），复制 `templates/app.json` 到 `bucket/<分类>/<应用名>.json`
2. 填 `version` / `url` / `hash` / `bin`（hash 用 `Get-FileHash <文件> -Algorithm SHA256` 实算）
3. 校验：`scoop install scoop/<应用名>` → `scoop uninstall <应用名>`
4. 提交推送
