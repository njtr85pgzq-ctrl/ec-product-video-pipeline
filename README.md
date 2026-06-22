# EC Product Video Pipeline

> 电商产品 → AI 生图 → 分镜故事板 → Seedance 视频。10 分钟出片。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

把拼多多/淘宝/Shopify 商品信息转成一支 15 秒可投放的产品短视频。本 skill 是 AI Agent 插件，不是给人看的 SOP。

**适用平台**: Claude Code / Codex CLI / OpenClaw / Cursor / 任何 AgentSkills 兼容 Agent

---

## 核心思路

```
不要直接拿商品信息去生成视频 ← 这是旧做法，80% 返工率

正确做法:
  商品信息 → 结构化生图 prompt → Storyboard(分镜)确认 → Seedance生成视频
                                  ↑
                          客户在这里确认，不改不往下走
```

---

## 安装

```bash
# 克隆到 Claude Code skills 目录
git clone https://github.com/njtr85pgzq-ctrl/ec-product-video-pipeline.git \
  ~/.claude/skills/ec-product-video-pipeline/

# 或直接复制
cp -r ec-product-video-pipeline ~/.claude/skills/
```

---

## 架构

```
SKILL.md                                  # 编排器 (3 Stage)
├── references/
│   ├── ec-product-image-prompt.md        # Stage 1: Seedream 5.0 生图提示词
│   ├── ec-product-storyboard.md          # Stage 2: 电商产品分镜表 (5-8格)
│   └── seedance-video-generator.md       # Stage 3: Seedance 2.0 API 调用
├── agents/
│   └── openai.yaml                       # Codex 平台元数据
└── README.md
```

---

## 依赖

| 层级 | 工具 | 用途 |
|------|------|------|
| Agent | Claude Code / Codex / OpenClaw | 编排执行 |
| 图片模型 | Seedream 5.0 Lite | 主图 + 附图 + 分镜图 |
| 视频模型 | Seedance 2.0 | 分镜图 → 视频片段 |
| 视觉提取 | Kimi Vision (可选) | 从商品截图提取信息 |
| 套餐 | 火山引擎 Agent Plan | 以上模型全包 |

---

## 版本

| 版本 | 变化 |
|------|------|
| **v1.0** | 初始：3 Stage 管线 (Image → Storyboard → Seedance)，适配火山引擎 Agent Plan |
| **v1.1** | 新增 Free 模式：支持即梦/可灵/通义万相免费工具，零成本出片 |

---

## License

[MIT](LICENSE)
