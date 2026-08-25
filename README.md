# PostFlow

PostFlow 是一个基于 Playwright 的多平台视频发布工具，可完成扫码登录、登录态复用、视频上传、标题与话题填写、封面设置以及定时发布。

> 本项目通过浏览器自动化操作各平台创作者后台，不使用官方上传 API。平台页面更新后，选择器和发布流程可能需要同步调整；批量发布前请先用测试账号或单条内容验证。

## 最近更新（2026-08）

| 平台 | 更新内容 |
| --- | --- |
| 抖音 | 适配“发布 / 定时发布”两种提交按钮；发布前尝试完成“内容由 AI 生成”自主声明，并保留旧版开关兜底。 |
| 小红书 | 恢复自定义封面上传并适配新版 `d-design` 弹窗；处理原创声明确认框和 AI 合成内容声明；修复残留遮罩及闭合 Shadow DOM 发布按钮导致的无法提交问题。 |
| 视频号 | 新增自定义封面 `cover_path`；新增 `require_cover` 严格模式；完善裁剪确认与二次确认；支持通过 `TENCENT_HOST_RESOLVER_RULES` 处理特定网络下的上传域名解析异常。 |
| 调试能力 | 三个平台可按需保存提交前截图；小红书新增只走完整填写流程、不执行发布的检查模式。 |

上述声明功能会按当前流程自动尝试设置。请仅在内容确实满足平台“原创”或“AI 生成”定义时使用，并在首次发布前人工核对最终页面状态。

## 支持平台

| 平台 | 上传器 | 使用入口 |
| --- | --- | --- |
| 抖音 | `uploader/douyin_uploader` | CLI、`examples/` |
| 视频号 | `uploader/tencent_uploader` | CLI、`examples/` |
| 小红书 | `uploader/xiaohongshu_uploader` | `examples/` |
| 快手 | `uploader/ks_uploader` | CLI、`examples/` |
| TikTok | `uploader/tk_uploader` | CLI、`examples/` |
| Bilibili | `uploader/bilibili_uploader` | `examples/` |
| 百家号 | `uploader/baijiahao_uploader` | `examples/` |

`uploader/xhs_uploader` 是旧版小红书实现，当前上传请使用 `uploader/xiaohongshu_uploader`。

## 快速开始

### 1. 准备环境

- Python 3.11（推荐）
- Google Chrome 或 Microsoft Edge
- Windows 用户先阅读 [Windows 安装指南](docs/INSTALL_WINDOWS.md)

```bash
git clone https://github.com/OWNER/REPOSITORY.git postflow
cd postflow

python3.11 -m venv venv
source venv/bin/activate
# Windows PowerShell: .\venv\Scripts\Activate.ps1

python -m pip install --upgrade pip setuptools wheel
pip install -r requirements-minimal.txt
python -m playwright install chromium

cp conf.example.py conf.py
# Windows PowerShell: Copy-Item conf.example.py conf.py
```

日常使用优先安装 `requirements-minimal.txt`。如需 Flask 管理后台，再安装完整依赖：

```bash
pip install -r requirements.txt
```

### 2. 配置浏览器

编辑 `conf.py`：

```python
from pathlib import Path

BASE_DIR = Path(__file__).parent.resolve()
LOCAL_CHROME_PATH = "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
LOCAL_CHROME_HEADLESS = False
```

常见 Chrome 路径：

| 系统 | 路径示例 |
| --- | --- |
| macOS | `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` |
| Linux | `/usr/bin/google-chrome` |
| Windows | `C:\Program Files\Google\Chrome\Application\chrome.exe` |

`LOCAL_CHROME_PATH` 留空时使用 Playwright 安装的 Chromium。本机 Chrome 通常更适合扫码登录和平台风控环境。

### 3. 登录并保存登录态

以抖音为例：

```bash
python examples/get_douyin_cookie.py
```

浏览器打开后完成扫码登录，登录态会写入 `cookies/douyin_uploader/account.json`。其他平台使用 `examples/get_*_cookie.py` 中对应的脚本。

也可以使用 CLI 登录。目前 CLI 支持 `douyin`、`tencent`、`tiktok` 和 `kuaishou`：

```bash
python cli_main.py douyin main login
```

### 4. 准备并上传视频

CLI 会读取与视频同名的 `.txt` 文件：第一行是标题，第二行是以空格分隔的话题。

```text
videos/demo.mp4
videos/demo.txt
```

`videos/demo.txt` 示例：

```text
这是视频标题
#话题一 #话题二
```

立即发布：

```bash
python cli_main.py douyin main upload videos/demo.mp4
```

定时发布：

```bash
python cli_main.py douyin main upload videos/demo.mp4 \
  --publish_type 1 \
  --schedule "2026-08-27 20:00"
```

小红书、Bilibili、百家号等平台请从 `examples/upload_video_to_*.py` 复制对应示例，再按实际账号、视频和发布时间调整参数。`publish_date=0` 表示立即发布，传入 `datetime` 表示定时发布。

## 封面与发布保护

抖音和小红书使用 `thumbnail_path` 指定封面；视频号使用 `cover_path`：

```python
app = TencentVideo(
    title=title,
    file_path=video_file,
    tags=tags,
    publish_date=0,
    account_file=account_file,
    cover_path="/absolute/path/to/cover.png",
    require_cover=True,
)
```

- `require_cover=False`：封面失败时使用平台默认封面继续发布。
- `require_cover=True`：封面不存在或上传失败时中止，不执行发表。

## 发布前检查与调试

三个主要上传器支持按需保存提交前截图：

```bash
POSTFLOW_DEBUG_SHOTS=1 POSTFLOW_SHOT_TAG=test python examples/upload_video_to_douyin.py
```

截图保存在 `.scratch/publish-shots/`。小红书还支持只检查、不发布：

```bash
POSTFLOW_INSPECT=1 POSTFLOW_DEBUG_SHOTS=1 \
  python examples/upload_video_to_xiaohongshu.py
```

调试截图和页面 HTML 可能包含账号页面信息，仅用于本地排查，不要上传或分享。

## 项目结构

```text
postflow/
├── uploader/                 # 各平台上传器
├── examples/                 # 登录与上传示例
├── docs/                     # 安装和发布文档
├── sau_backend.py            # Flask 管理后端
├── sau_frontend/             # Vue 管理前端
├── cli_main.py               # 命令行入口
├── conf.example.py           # 配置模板
├── requirements-minimal.txt  # CLI 推荐依赖
└── requirements.txt          # 完整依赖
```

## 安全说明

- `cookies/`、`account.json`、`token.pickle` 和 `conf.py` 可能包含登录态或本机信息，禁止提交。
- 不要在多个自动化任务中同时复用同一账号登录态。
- 平台规则、定时范围和内容声明要求可能变化，正式批量发布前请人工验证。
- 使用本项目产生的账号、内容及平台风险由使用者自行承担。

## 更多文档

- [抖音 / 小红书发布手册](docs/PUBLISH_GUIDE.md)
- [Windows 安装指南](docs/INSTALL_WINDOWS.md)
- [后端说明](sau_backend/README.md)
- [前端说明](sau_frontend/README.md)

## 参与开发

欢迎通过 Issue 或 Pull Request 反馈问题。提交问题时请提供平台、Python 版本、复现步骤和脱敏后的关键日志；不要附带 Cookie、Token、二维码或账号信息。

## 许可证

本项目采用 [MIT License](LICENSE)。
