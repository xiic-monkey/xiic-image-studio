# xiic-image-studio

本地优先的 AI 生图工作台（Tauri 2 桌面端，macOS 优先，兼容 Windows）。
接入任意供应商 / 中转站的生图 API，提示词、参数、任务与成品图全部留在本机。

> 填 Key + Base URL，生图这件事在本地跑起来，图留在自己手里。

## 界面预览

> 以下截图使用演示数据（模型、提示词与示例图均为占位内容），界面为浅色主题。

![工作台：提示词、参考图、参数与任务队列](docs/screenshots/workbench.webp)

| ![画廊](docs/screenshots/gallery.webp) | ![提示词模板库](docs/screenshots/template-library.webp) |
|---|---|
| **画廊**：缩略墙、收藏、筛选、批量操作与导出 | **提示词模板**：49 个结构化模板，填槽位即合成 |
| ![大图预览](docs/screenshots/gallery-preview.webp) | ![供应商与模型](docs/screenshots/providers.webp) |
| **大图预览**：回填参数、存为配方、继续生成 | **供应商与模型**：多协议连接，模型可复用挂载 |

## 特性

- **十套协议适配**：同一套界面接 OpenAI Images、Chat 生图、Gemini 原生、Midjourney Proxy、
  火山方舟（豆包 Seedream）、阿里百炼（万相 / Qwen-Image）、Stability、Ideogram、
  Black Forest Labs FLUX、MiniMax；协议按**请求形状**划分，中转站友好（支持自定义 Header）。
- **供应商 × 模型多对多**：供应商只是连接（Base URL / Key / Header），模型是一等实体且协议归模型；
  同一模型可挂多家供应商，一家供应商也可挂多个不同协议的模型。内置 12 个常用供应商模板。
- **模型能力表**：按 `协议 × 模型` 推导尺寸、质量、seed、参考图、蒙版等实际可用的参数，
  适配器、GUI、CLI 读同一份；支持在模型库对单个模型用 JSON 覆写能力，给非标准中转站用。
- **生成工作台**：文生图 / 图生图（最多 4 张参考图，支持拖拽、粘贴、画廊选图）、
  局部重绘（Canvas 蒙版）、尺寸 / 质量 / 种子、种子扫描、MJ U/V 扩展操作。
- **任务队列**：提交 → 排队 → 并发执行 → 重试 → 取消，实时进度，失败原因落库；
  图生图会把参考图快照落盘，重试不会退化成文生图。
- **本地画廊**：缩略墙、搜索与筛选、收藏、预览（缩放 / 平移 / 左右切换）、参数回填、
  批量选择（并排对比 / 收藏 / 淘汰）、「加入参考图 / 继续生成 / 存为配方」右键菜单、
  导出 JSONL（可原样导回再跑一遍）与打包导出（图片 + 记录 + 数据库快照 + 供应商配置）。
- **提示词模板库**：内置 49 个结构化模板、7 大类（角色设计 / 人物摄影 / 电商产品 / 插画风格 /
  场景分镜 / 设计品牌 / 社媒物料），选模板 → 填槽位 → 实时预览合成 → 插入工作台；
  带建议比例，会按当前模型能力自动挑合法尺寸。
- **配方预设**：把提示词 + 尺寸 + 质量 + 种子 + 供应商 + 模型存成可复用配方。
- **图片工具箱**（ffmpeg sidecar）：webp / avif / png 转换、批量压缩、GIF 合成、
  视频抽帧做参考图、改尺寸。
- **CLI 无头模式**：`generate` / `providers` / `export` 子命令，零端口、跑完即退，
  与 GUI 共用同一个数据库和图库；配套一份 agent 可读的 skill（见下文）。

## 支持的协议

| 协议 | 端点 | 典型模型 |
|---|---|---|
| `openai_images` | `POST {base}/v1/images/generations` / `edits` | gpt-image、dall-e-3、Flux、seedream |
| `openai_chat_image` | `POST {base}/v1/chat/completions`（从回复解析图片 URL / b64） | gpt-4o-image、Grok image、通义万相、nano-banana |
| `gemini_native` | `POST {base}/v1beta/models/{m}:generateContent` | gemini-2.5-flash-image、Imagen |
| `midjourney_proxy` | `/mj/submit/imagine` + `/mj/task/{id}/fetch` 轮询 | midjourney 系（含垫图、U/V） |
| `volcengine_ark` | `POST {base}/api/v3/images/generations` | 豆包 Seedream、即梦 |
| `dashscope` | 万相异步任务 / Qwen-Image 多模态生成 | 通义万相 wan2.x、Qwen-Image 3.0 |
| `stability` | `POST {base}/v2beta/stable-image/generate/{model}` | Stable Image Core/Ultra、SD3.5 |
| `ideogram` | `POST {base}/v1/{model}/generate` | Ideogram 4/3 |
| `flux_bfl` | `POST {base}/v1/{model}` + 轮询 `polling_url` | FLUX.2 pro/max/flex/klein |
| `minimax` | `POST {base}/v1/wand/minimax-image/generation`（带参考图走 `/edits`） | MiniMax H3-Image |

另有模型发现（拉 `/v1/models` 筛出疑似图像模型并猜协议）、连通性测试、自定义 Header。

## 技术栈

| 层 | 选型 |
|---|---|
| 桌面框架 | Tauri 2 |
| 前端 | React 19 + TypeScript + Vite + Tailwind CSS v4 + Zustand |
| 本地存储 | SQLite（rusqlite，Rust 侧直连） |
| 密钥存储 | AES-256-GCM + 机器绑定密钥（API Key 不落 SQLite 明文、不进导出包） |
| HTTP | Rust reqwest |
| 媒体处理 | image crate（缩略图）+ ffmpeg sidecar（格式转换、视频抽帧） |

## 快速开始

### 环境要求

- Node.js 22+
- Rust stable（含 `cargo`）
- 对应平台的 Tauri 2 系统依赖（macOS 需 Xcode Command Line Tools；Linux 需 webkit2gtk 等，详见
  [Tauri 官方文档](https://v2.tauri.app/start/prerequisites/)）
- 可选：系统 `ffmpeg`（`brew install ffmpeg`），工具箱与打包会用到

### 启动开发

```bash
npm install
npm run tauri dev
```

前端单独调试 / 构建：

```bash
npm run dev        # Vite，端口 1422
npm run build      # tsc + vite build
```

### 构建发布包

```bash
./scripts/fetch-ffmpeg.sh   # 打包前拉取 ffmpeg sidecar（macOS arm64，43MB，不进 git）
npm run tauri build
```

sidecar 由 GitHub Release（tag `ffmpeg-v1`）提供；其他平台可自行放置
`src-tauri/binaries/ffmpeg-<target-triple>`，或让应用回退到系统 ffmpeg。
日常 `tauri dev` 不需要该脚本。

### 首次使用

1. 打开应用，在「供应商」页添加连接（内置 12 个模板：OpenAI / OpenRouter / SiliconFlow /
   Gemini / 火山方舟 / 阿里云百炼（万相）/ 阿里云百炼 OpenAI 兼容模式 / Stability / Ideogram /
   BFL FLUX / MiniMax / Recraft），填入 Base URL 与 API Key，一键测试连通性。
2. 在「模型」区挂载模型并设默认；没有列表端点的协议可手动登记模型名与协议。
3. 回到「工作台」选供应商与模型，填提示词，生成；结果进入「画廊」。

模型版本策略：同一模型家族只登记最新两版（如 Seedream 5.5 / 5.0），能力表按模型名前缀匹配，
新版本自动继承。Recraft、Qwen-Image 等有 OpenAI 兼容端点的模型直接用 `openai_images`
协议 + 一条能力规则即可，不必单写适配器。

## CLI 无头模式

不带参数启动图形界面；带子命令进入无头模式，与 GUI 写同一张 SQLite、同一个 `images/` 目录，
产物在 GUI 中通过轮询自动出现。支持 `--flag=value` 内联写法。

```bash
# 查看已配置的供应商（含能力表与关联模型）
xiic-image-studio providers --json

# 文生图
xiic-image-studio generate --prompt "一只戴帽子的猫" --json

# 图生图（--ref 可重复，最多 4 张）
xiic-image-studio generate --prompt "改成夜景" --ref /abs/path/orig.png --json

# 导出画廊记录为 JSONL（字段与 GUI「导入批量」一致，可原样导回）
xiic-image-studio export --out /abs/path/out.jsonl --fav
```

`generate` 选项：`--prompt`（必填）、`--ref`、`--provider <名称|id>`、`--model <名称|id>`、
`-n <1..8>`、`--size`、`--quality`、`--seed`、`--json`。
`size` / `quality` / `seed` 按能力表裁剪；参考图能力不满足时明确报错，不静默丢弃。
完整参数、输出契约与退出码见
[CLI 参考](docs/skill/xiic-image-studio/references/cli-reference.md)。

**配套 skill**：`docs/skill/xiic-image-studio/` 是一份与具体 agent 无关的渐进式 skill
（`SKILL.md` + `references/` + `scripts/xiic.mjs` 封装脚本）。脚本按
`XIIC_IMAGE_STUDIO_BIN` → PATH → `src-tauri/target/release/` → `/Applications/...app`
的顺序定位二进制；找不到时退出码 127。

## 数据与存储

- 应用数据目录：`<系统 data_dir>/com.xiic.image-studio`
  （macOS：`~/Library/Application Support/com.xiic.image-studio`；
  Windows：`%APPDATA%\com.xiic.image-studio`；Linux：`~/.local/share/com.xiic.image-studio`）
- 数据库：`image-studio.db`（SQLite，WAL + 10s busy_timeout），GUI 与 CLI 共用。
- 图片：`images/<task_id>/` 落盘，元数据入 `images` 表；参考图快照在 `images/.refs/<uuid>/`。
- API Key：经 AES-256-GCM 加密后存库（密钥由固定盐 + 本机硬件 UUID 派生），**不进 git、
  不进打包导出**；换机器后需重新填写 Key。
- 旧版本数据库会在启动时自动迁移（外键重建、供应商 × 模型拆分等）；也可离线执行
  `cargo run --example migrate_db -- "<db 路径>"`。

## 开发与测试

```bash
npm test            # eslint src + 前端纯函数单测（node --test）
npx tsc --noEmit    # 前端类型检查
npm run build

cd src-tauri
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test --lib
cargo check --examples
```

以上命令即 CI（`.github/workflows/ci.yml`）执行的全部检查；Rust job 在 macOS runner 上跑，
并会先执行 `scripts/fetch-ffmpeg.sh`。

## 目录结构

```
src/                      # 前端（React + TS）
  views/                  # 工作台 / 画廊 / 供应商 / 提示词 / 工具箱
  hooks/                  # 轮询、草稿、提交、加参考图
  components/ ui/ stores/ # 通用组件、控件规格、Zustand store
  lib/                    # 纯函数 + 单测（提交语义、能力收敛、模板合成、蒙版几何…）
  templates/              # 内置提示词模板库（按分类分文件）
src-tauri/src/
  capabilities.rs         # 协议 × 模型能力表（唯一事实源）
  provider/ model/        # 连接与模型实体、多对多关联
  generate/               # pipeline（唯一编排层）、十协议适配器、出图落库
  cli.rs                  # generate / providers / export 无头模式
  media.rs crypto.rs      # ffmpeg sidecar、缩略图；本地密钥
  storage.rs gallery.rs sessions.rs prompts.rs presets.rs
docs/
  DESIGN.md               # 设计文档（架构、数据模型、决策记录、已知限制）
  skill/                  # 可被任意 agent 装载的 CLI skill
scripts/fetch-ffmpeg.sh   # 打包前拉取 ffmpeg sidecar
```

## 文档

- [设计文档](docs/DESIGN.md) —— 架构、协议适配、数据模型、里程碑、关键决策与已知限制
- [CLI 参考](docs/skill/xiic-image-studio/references/cli-reference.md)
- [参考图说明](docs/skill/xiic-image-studio/references/reference-images.md)
- [故障排查](docs/skill/xiic-image-studio/references/troubleshooting.md)

## 已知限制

- 需要本机有可用的 `ffmpeg`（或已拉取 sidecar）才能使用图片工具箱；macOS 上 brew 版 ffmpeg
  默认不带 libwebp，选 webp 会报错，打包用 sidecar 自带。
- `seed` 是否下发由能力表决定：OpenAI Images 规范没有该字段，不支持种子扫描；
  MJ 协议没有 size 字段，模板比例改为追加 `--ar`。
- 打包导出不含 API Key（数据库密文换机器解不开），需在目标机器重填。
- 批量开关与蒙版涂抹的底层逻辑有单测覆盖，UI 接线仍待人工验收；
  GUI 与 CLI 的完整运行时冒烟验证尚未执行（详见设计文档 §12）。
- MCP 模式已移除，`--mcp` 会报错提示改用 CLI 子命令。
