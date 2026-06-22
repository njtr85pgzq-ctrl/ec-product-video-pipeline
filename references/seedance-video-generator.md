# Seedance 2.0 视频生成参考

把分镜故事板转为 Seedance 2.0 API 调用。基于火山引擎 Agent Plan 的 Seedance 2.0 能力。

## Seedance 2.0 关键能力

| 能力 | 说明 | 本管线用途 |
|------|------|----------|
| **图生视频** | 输入一张图 + 运动描述 → 输出 N 秒视频 | **主要模式**：分镜图作为首帧/关键帧 |
| **文生视频** | 纯文字 prompt → 视频 | 备选：简单场景直接文生 |
| **首尾帧控制** | 给首帧 + 尾帧图 → 补间生成 | 转场过渡片段 |
| **运动幅度** | 控制画面运动程度 (motion: 0-10) | 产品展示用低运动(1-3)，使用演示用中(4-6) |
| **视频时长** | 单次生成 2-8 秒 | 每格分镜的时长适配 |

## 模式选择矩阵

| 分镜阶段 | 推荐模式 | 原因 |
|---------|---------|------|
| 钩子 (Hook) | 图生视频 | 需要精确控制开场画面 |
| 痛点/场景 | 文生视频或图生视频 | 场景可用文生，产品露出用图生 |
| 产品亮相 | 图生视频 | 产品画面必须精确 |
| 卖点特写 | 图生视频 | 微距/材质细节需要图控 |
| 使用演示 | 图生视频 (motion: 4-6) | 手部动作需要中等运动 |
| 效果对比 | 图生视频 (首尾帧) | 前后对比两张图→补间 |
| 信任卡 | 图生视频 (motion: 0-1) | 信息卡片几乎不运动 |
| CTA | 图生视频 (motion: 1-2) | 产品定帧+轻微光效 |

## API 调用格式（参考）

> **注意**：以下为 Seedance 2.0 的标准调用格式。实际 API endpoint 和参数名请参照火山引擎官方文档确认。Agent Plan 可能提供 SDK 封装。

### 单次图生视频调用（参考）

```json
{
  "model": "seedance-2.0",
  "mode": "image-to-video",
  "input_image": "[分镜图的URL或base64]",
  "prompt": "[运动描述，中文/英文均可]",
  "duration": 2,
  "motion": 3,
  "aspect_ratio": "16:9",
  "negative_prompt": "扭曲，变形，闪烁，抖动，模糊，鬼影，崩坏"
}
```

### 文生视频调用（参考）

```json
{
  "model": "seedance-2.0",
  "mode": "text-to-video",
  "prompt": "[完整的场景+产品+运动描述]",
  "duration": 4,
  "motion": 5,
  "aspect_ratio": "16:9",
  "negative_prompt": "扭曲，变形，闪烁，文字，LOGO错误，崩坏"
}
```

### 首尾帧控制调用（参考）

```json
{
  "model": "seedance-2.0",
  "mode": "frame-to-frame",
  "first_frame": "[首帧图的URL或base64]",
  "last_frame": "[尾帧图的URL或base64]",
  "prompt": "[过渡运动描述]",
  "duration": 2,
  "motion": 4,
  "aspect_ratio": "16:9"
}
```

## 每格运动描述模板

分镜表里每格的 "Seedance Prompt 草稿" 应包含：

```
[主体: 产品/场景/人物]，[动作: 旋转/推近/划过/静止]，
[速度: 缓慢/流畅/快速]，[光线变化: 无/光晕扩散/光影流转]，
[背景: 保持虚化/逐渐清晰/切换]，[特殊: 粒子/水花/风动]
```

### 常见产品视频运动的 Seedance Prompt

| 效果 | Prompt | motion |
|------|--------|--------|
| 产品缓慢旋转 | "product slowly rotating on turntable, smooth 360 rotation, studio lighting, stable" | 2 |
| 微距推进 | "slow macro push in, detail reveal, shallow depth of field, elegant" | 2 |
| 手部安装演示 | "hands installing the part, natural movement, steady action, real usage" | 5 |
| 场景切换（痛点→产品） | "transition from dark/problem scene to bright/solution scene, smooth dissolve" | 4 |
| 文字卡片叠加 | "product holds still, information cards slide in from bottom, clean UI overlay" | 1 |
| 前后对比 | "before/after transformation, split screen reveal, clean wipe" | 3 |
| 社交证明滚动 | "review cards scrolling up slowly, 5-star ratings, warm tone" | 1 |
| CTA定帧 | "product hero shot, minimal camera movement, subtle light pulse on CTA button" | 1 |

## 批量生成脚本（Node.js 参考）

产出文件 `seedance_gen.js`，用户拿到后可以直接 `node seedance_gen.js` 执行：

```javascript
// Seedance 2.0 批量视频生成脚本
// 基于分镜表，逐个调用 Seedance 图生视频

const API_KEY = process.env.VOLCANO_API_KEY || 'YOUR_API_KEY_HERE';
const API_ENDPOINT = 'https://ark.cn-beijing.volces.com/api/v3/video/generate'; // 请以官方文档为准

const shots = [
  // 来自分镜表 Stage 2 的输出
  { id: 1, mode: 'image-to-video', prompt: '...', imageUrl: '...', duration: 1.5, motion: 3 },
  { id: 2, mode: 'image-to-video', prompt: '...', imageUrl: '...', duration: 1.5, motion: 4 },
  // ... 逐格填入
];

async function generateShot(shot) {
  const payload = {
    model: 'seedance-2.0',
    mode: shot.mode,
    input_image: shot.imageUrl,
    prompt: shot.prompt,
    duration: Math.ceil(shot.duration),
    motion: shot.motion,
    aspect_ratio: '16:9',
    negative_prompt: '扭曲，变形，闪烁，抖动，模糊，鬼影，崩坏，文字错误'
  };

  console.log(`[Shot ${shot.id}] Generating...`);
  const response = await fetch(API_ENDPOINT, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${API_KEY}` },
    body: JSON.stringify(payload)
  });
  const result = await response.json();
  console.log(`[Shot ${shot.id}] Done: ${result.task_id || result.video_url || JSON.stringify(result)}`);
  return result;
}

async function main() {
  console.log(`开始生成 ${shots.length} 个视频片段...`);
  for (const shot of shots) {
    await generateShot(shot);
    // 避免速率限制
    await new Promise(r => setTimeout(r, 2000));
  }
  console.log('全部生成完成');
  console.log('拼接建议: 使用剪映/CapCut，按上述顺序拼接，转场: 直切为主，叠化用于情绪过渡');
}

main();
```

## 输出格式

```markdown
## 阶段3: Seedance 视频生成

### 调用概览
- 总片段数: N
- 总视频时长: X 秒
- 模式: 图生视频为主

### 逐格调用参数

| 格 | 模式 | Prompt | 首帧来源 | 时长 | motion |
|----|------|--------|---------|------|--------|
| 1 | image-to-video | ... | 分镜图1 | 1.5s | 3 |
| ... | ... | ... | ... | ... | ... |

### 批量生成脚本
已输出到 `~/ec-video-outputs/[产品名]-seedance-gen.js`
运行: `node ~/ec-video-outputs/[产品名]-seedance-gen.js`

### 后期拼接建议
1. 工具: 剪映 / CapCut / Premiere
2. 转场: 直切(Cut)为主(4-5处) + 叠化(Dissolve)1-2处(痛点→产品, 效果→CTA)
3. 音乐: [根据产品调性推荐风格 + BPM]
4. 字幕: 每格叠加关键卖点文字(2-4字)，CTA格显示价格
5. 调色: 统一LUT，暖调/冷调/中性
```

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 产品变形 | motion 太高 | motion降到1-3，产品为主体的画面要稳 |
| 画面闪烁 | 图生视频光照不一致 | 分镜图的光线方向要保持一致 |
| 运动不符合预期 | prompt描述不够具体 | 用"缓慢旋转""从左到右""定帧"这种明确方向词 |
| 生成时间太长 | 多任务排队 | 一次提交不超过5个任务，间隔2秒 |

## Related Skills

- `ec-product-image-prompt` — 生成分镜图（首帧/尾帧的来源）
- `ec-product-storyboard` — 分镜表（本文件的输入来源）
- `storyboard-video-previs` — 影视级分镜参考
