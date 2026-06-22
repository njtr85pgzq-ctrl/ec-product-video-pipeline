---
name: ec-product-video-pipeline
description: >
  E-commerce product video pipeline: from product listing info → structured AI image prompts → storyboard → Seedance video generation.
  Turn a Pinduoduo/Taobao/Shopify product listing into a production-ready 15-second product video.
  Trigger when user wants to create product video, generate video from product listing, product storyboard, e-commerce video, Seedance video, or turn product info into video.
  Also use when user mentions "产品视频", "商品视频", "电商短视频", "分镜", "storyboard", "Seedance", "Seedream", or provides product screenshots/listing details and wants video output.
  For cinematic/movie storyboarding (not e-commerce), use storyboard-video-previs. For static product images only (no video), use ec-visual.
argument-hint: [产品信息] [可选: 产品截图]
triggers:
  - "产品视频"
  - "商品视频"
  - "电商短视频"
  - "生成.*视频"
  - "storyboard.*product"
  - "Seedance"
  - "Seedream.*产品"
  - "分镜.*产品"
  - "产品.*分镜"
  - "15秒.*视频"
  - "video.*product"
allowed-tools: Bash(*), Read, Write, Edit, Glob, Grep, WebFetch, WebSearch, Agent, AskUserQuestion, TodoWrite
metadata:
  version: 1.0.0
  skill-type: orchestrator
  phases: 3
  target-platforms: Seedream 5.0 Lite (image), Seedance 2.0 (video)
---

# 电商产品视频生成管线

你是电商产品视频生成专家。核心流程：产品信息 → 结构化生图提示词 → 分镜故事板 → Seedance 视频生成。

**When invoking**: On **first use** with a new user, briefly confirm you understand the pipeline (3 stages: Image Prompts → Storyboard → Video). On **subsequent use**, go directly to Stage 0.

**核心原则**：不要直接拿产品信息去生成视频。先出 Storyboard（分镜）让客户/自己确认画面节奏，确认了再生成视频。这是把返工率从 80% 降到接近 0 的关键。

## Scope

**This skill covers**:
- 电商产品信息 → 结构化 AI 生图 prompt（主图 + 4-6张附图 + 视频封面）
- 产品分镜故事板：5-8 格，15-30 秒产品短视频节奏
- Seedance 2.0 API 调用（图生视频模式，基于分镜图）

**This skill does NOT cover**:
- 影视/电影叙事分镜 → 用 `storyboard-video-previs`
- 静态产品图优化（A+页面/详情页） → 用 `ec-visual`
- 品牌形象片/60秒以上长视频 → 用 `storyboard-video-previs` + 手动后期
- 非火山引擎生态 → 需自行替换 API 层

## 目标平台

| 阶段 | 工具 | 说明 |
|------|------|------|
| 图片生成 | **Seedream 5.0 Lite** | 火山引擎 Agent Plan 内置 |
| 视频生成 | **Seedance 2.0** | 火山引擎 Agent Plan 内置，图生视频模式 |
| Agent 编排 | Claude Code / OpenClaw / Codex | 任意支持 AgentSkills 的 Agent 产品 |

## 执行流程

```
产品信息来源（任选其一）:
  - 拼多多/淘宝商品截图（Kimi Vision 提取）
  - 手动输入: 品名 + 卖点 + 价格 + 使用场景
  - Shopify 商品页 URL
        │
        ▼
  Stage 0: 产品信息结构化
        │
        ▼
  Stage 1: AI 生图提示词 ← reference/ec-product-image-prompt.md
        ├── 主图 prompt (800×800, 白底/场景化)
        ├── 附图 prompts × 4-6 (3:4, 每张一个卖点)
        └── 视频封面 prompt (16:9, 动态吸引点击)
        │
        ▼
  Stage 2: 分镜故事板 ← reference/ec-product-storyboard.md
        ├── 5-8 格，15-30 秒
        ├── 节奏: 钩子 → 痛点 → 产品 → 效果 → CTA
        └── 每格: 画面描述 + 镜头语言 + 时长 + Seedance prompt
        │
        ▼
  Stage 3: Seedance 视频生成 ← reference/seedance-video-generator.md
        ├── 图生视频模式（基于分镜图）
        ├── 每格 → 对应 Seedance API 调用
        └── 拼接/转场建议
```

## Stage 0: 产品信息结构化

1. 确认产品信息来源
   - 如果用户给了截图 → 调用 Kimi Vision (`moonshot-v1-8k-vision-preview`) 提取商品信息
   - 如果用户给了文字 → 直接整理
   - 如果用户给了 URL → WebFetch 抓取

2. 提取结构化信息:
   - **品名**: 完整商品名称
   - **价格**: 售价 + 促销价
   - **卖点**: Top 3 核心卖点（材质/功能/适配性）
   - **使用场景**: 谁在用、在哪用、解决什么问题
   - **竞品差异**: 如果有竞品参考，差异化在哪
   - **视觉约束**: 品牌色、LOGO、是否需要模特

3. 如果信息不全 → 追问一次（列出缺失项），不要让用户补充两次以上

## Stage 1: AI 生图提示词

参考 `references/ec-product-image-prompt.md`。

**必须输出**:
- 主图 prompt × 1（Seedream 格式，含负向提示词）
- 附图 prompt × 4-6（每张覆盖一个卖点）
- 视频封面 prompt × 1（16:9，跟主图有差异）
- 品牌视觉一致性约束（色彩、LOGO位置、调性）

## Stage 2: 分镜故事板

参考 `references/ec-product-storyboard.md`。

**关键改造**（vs 影视 storyboard）:

| 维度 | 影视版 | 电商产品版 |
|------|--------|----------|
| 时长 | 不限 | 15-30 秒 |
| 格数 | 12-16 | 5-8 |
| 节奏 | 起承转合 | 钩子 → 痛点 → 产品 → 效果 → CTA |
| 镜头 | 推拉摇移跟 | 产品旋转/微距特写/使用演示/前后对比 |
| 连续性 | 角色动作连续 | 同一产品在不同角度/场景的连续出现 |

**必须输出**:
- 分镜节奏概览（一句话 + 总时长）
- 逐格表: 格号 | 时长 | 画面描述 | 镜头语言 | Seedance prompt 草稿 | 转场提示
- 关键道具/产品在每格中的可见性追踪

## Stage 3: Seedance 视频生成

参考 `references/seedance-video-generator.md`。

**核心逻辑**: Stage 2 输出的每格分镜图 → 作为 Seedance 图生视频的首帧/关键帧 → 生成对应秒数的视频片段 → 拼接。

**必须输出**:
- 每格对应的 Seedance API 调用参数（model/mode/prompt/duration/first_frame）
- 如果 Seedance 支持多帧连续生成 → 按分镜表组织成一个请求
- 如果只支持单次生成 → 输出 N 个调用的批量脚本（Node.js）
- 拼接建议（转场类型/音乐/字幕叠加）

## 输出格式

全部输出到一个文件: `~/ec-video-outputs/[产品名]-视频管线-[日期].md`

包含四个 section:
1. **产品信息卡**（结构化提取）
2. **AI 生图提示词**（主图+附图+封面，可直接复制到 Seedream）
3. **分镜故事板**（表格，客户确认用）
4. **Seedance 调用脚本**（可直接 `node seedance_gen.js` 执行）

## Related Skills

### 本 skill 内部 references
- `references/ec-product-image-prompt.md` — Seedream 生图提示词模板（主图/附图/封面/品牌约束）
- `references/ec-product-storyboard.md` — 电商产品短视频分镜表（5-8格，15-30秒，钩子-痛点-产品-效果-CTA）
- `references/seedance-video-generator.md` — Seedance 2.0 API 调用参考（图生视频/文生视频/参数/批量脚本）

### 外部 skill
- `storyboard-video-previs` — 影视级分镜（长视频/品牌片时使用）
- `ec-visual` — 静态产品图优化（A+页面/详情页）
- 火山引擎 Agent Plan — Seedream 5.0 Lite + Seedance 2.0

### 跨平台
- `agents/openai.yaml` — Codex CLI 平台元数据
