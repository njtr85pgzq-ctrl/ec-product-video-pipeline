---
name: ec-product-video-pipeline
description: >
  E-commerce product video pipeline: from product listing info → structured AI image prompts → storyboard → video generation prompts.
  Turn a Pinduoduo/Taobao/Shopify product listing into a 15-second product video. Supports both API mode (Seedance/Seedream) and free mode (即梦/可灵/通义万相).
  Trigger when user wants to create product video, generate video from product listing, product storyboard, e-commerce video, or turn product info into video.
  Also use when user mentions "产品视频", "商品视频", "电商短视频", "分镜", "storyboard", "产品视频", "生成.*视频", "15秒.*视频".
  For cinematic/movie storyboarding (not e-commerce), use storyboard-video-previs. For static product images only (no video), use ec-visual.
argument-hint: [产品信息] [可选: 产品截图]
triggers:
  - "产品视频"
  - "商品视频"
  - "电商短视频"
  - "生成.*视频"
  - "storyboard.*product"
  - "分镜.*产品"
  - "产品.*分镜"
  - "15秒.*视频"
  - "video.*product"
allowed-tools: Bash(*), Read, Write, Edit, Glob, Grep, WebFetch, WebSearch, Agent, AskUserQuestion, TodoWrite
metadata:
  version: 1.1.0
  skill-type: orchestrator
  phases: 3
  modes: free (即梦/可灵/通义万相), api (Seedance/Seedream)
---

# 电商产品视频生成管线

你是电商产品视频生成专家。核心流程：产品信息 → 结构化生图提示词 → 分镜故事板 → 视频生成。

**When invoking**: On **first use** with a new user, briefly confirm you understand the pipeline. On **subsequent use**, go directly to Stage 0.

**核心原则**：不要直接拿产品信息去生成视频。先出 Storyboard（分镜）让客户/自己确认画面节奏，确认了再生成视频。这是把返工率从 80% 降到接近 0 的关键。

## 两种模式

| 模式 | 图片 | 视频 | 适用场景 |
|------|------|------|---------|
| **Free**（默认） | 即梦/通义万相/可灵（免费额度）| 即梦/可灵（免费额度）| 日常，零成本 |
| **API** | Seedream API 按量 | Seedance API 按量 | 批量，需要自动化 |

本 skill 默认使用 **Free 模式**。如果你有 API Key，告诉我即可切换到 API 模式。

## Scope

**This skill covers**:
- 电商产品信息 → 多平台通用 AI 生图 prompt（主图 + 附图 + 视频封面）
- 产品分镜故事板：5-8 格，15-30 秒产品短视频节奏
- 免费工具的逐格生成操作指南

**This skill does NOT cover**:
- 影视/电影叙事分镜 → 用 `storyboard-video-previs`
- 静态产品图优化（A+页面/详情页） → 用 `ec-visual`
- 品牌形象片/60秒以上长视频 → 用 `storyboard-video-previs` + 手动后期

## 免费工具矩阵

| 工具 | 图片 | 视频 | 免费额度 | 入口 |
|------|:--:|:--:|---------|------|
| **即梦 (Jimeng)** | ✅ | ✅ | 每日60积分（~10次） | jimeng.jianying.com |
| **可灵 (Kling)** | ✅ | ✅ | 每日6次 | kling.kuaishou.com |
| **通义万相** | ✅ | ✅ | 免费额度较多 | wan.aliyun.com |
| **智谱清影** | ✅ | ✅ | 开源免费（需GPU） | 本地部署 |

## 执行流程

```
产品信息来源（任选其一）:
  - 拼多多/淘宝商品截图（Kimi Vision 提取）
  - 手动输入: 品名 + 卖点 + 价格 + 使用场景
        │
        ▼
  Stage 0: 产品信息结构化
        │
        ▼
  Stage 1: AI 生图提示词 ← reference/ec-product-image-prompt.md
        ├── 主图 prompt (800×800)
        ├── 附图 prompts × 4-6 (3:4)
        ├── 视频封面 prompt (16:9)
        └── 每个 prompt 标注：推荐用哪个免费工具
        │
        ▼
        → 用户复制 prompt → 打开即梦/可灵/通义万相 → 生成图片 → 保存
        │
        ▼
  Stage 2: 分镜故事板 ← reference/ec-product-storyboard.md
        ├── 5-8 格，15 秒
        ├── 节奏: 钩子 → 痛点 → 产品 → 效果 → CTA
        └── 每格: 画面描述 + 镜头语言 + 时长 + 视频生成 prompt
        │
        ▼
        → 用户复制每格画面描述 → 去免费工具生成分镜图 → 确认节奏
        │
        ▼
  Stage 3: 视频生成操作指南 ← reference/free-tools-guide.md
        ├── 推荐工具 + 操作步骤
        ├── 逐格生成参数（可直接复制粘贴）
        └── 拼接建议（剪映免费模板）
```

## Stage 0: 产品信息结构化

1. 如果用户给了截图 → 调用 Kimi Vision (`moonshot-v1-8k-vision-preview`) 提取商品信息
2. 如果用户给了文字 → 直接整理
3. 如果用户给了 URL → WebFetch 抓取

提取:
- **品名** / **价格** / **Top 3 卖点** / **使用场景** / **视觉约束**（品牌色/LOGO）

## Stage 1: AI 生图提示词

参考 `references/ec-product-image-prompt.md`。

为每个 prompt 标注**推荐工具**（即梦/可灵/通义万相），不同工具的 prompt 风格不同：
- **即梦**: 中文为主，场景感强，支持参考图
- **可灵**: 支持中英文，电商产品质感好
- **通义万相**: 国风强，中文理解好，免费额度多

**必须输出**: 主图 × 1 + 附图 × 4-6 + 视频封面 × 1，每个带推荐工具标签 + 复制即用的 prompt

## Stage 2: 分镜故事板

参考 `references/ec-product-storyboard.md`。

节奏: 钩子(0-1.5s) → 痛点(1.5-3s) → 产品亮相(3-5s) → 卖点1(5-8s) → 卖点2(8-10s) → 效果(10-12s) → 信任(12-13.5s) → CTA(13.5-15s)

## Stage 3: 视频生成

参考 `references/free-tools-guide.md`。

**不写代码，只给操作指南**。每格给出可直接复制到免费工具的 prompt，标注用哪个工具去生成。

## 输出格式

写入 `~/ec-video-outputs/[产品名]-视频管线-[日期].md`

```markdown
# [产品名] 15秒产品视频 — 完整管线

## 📋 产品信息卡
[结构化提取]

## 🖼 Stage 1: 生图提示词
| 编号 | 类型 | 尺寸 | 推荐工具 | Prompt（复制即用） |
|------|------|------|---------|-------------------|
| 1 | 主图 | 800×800 | 即梦 | ... |

## 🎬 Stage 2: 分镜故事板
[逐格表]

## 🎥 Stage 3: 视频生成操作指南
[每格去哪个工具、用什么参数、如何拼接]
```

## Related Skills

- `references/ec-product-image-prompt.md` — 多平台生图提示词（即梦/可灵/通义万相）
- `references/ec-product-storyboard.md` — 电商分镜表（5-8格，15秒）
- `references/free-tools-guide.md` — 免费工具操作指南（即梦/可灵/通义万相/智谱）
- `references/seedance-video-generator.md` — API 模式（有 Key 时用）
- `storyboard-video-previs` — 影视级分镜参考
