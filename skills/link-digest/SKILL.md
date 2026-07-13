---
name: link-digest
description: 收到链接后提取正文、结构化总结、闭环逻辑拆解、生成飞书语音消息推送，实现"听文章"学习闭环。触发场景：大Joe发来URL（公众号、网页、文章等），或说"帮我读一下""消化一下这篇文章"。
---

# Link Digest — 链接消化 Skill

> 收到链接 → 提取正文 → 结构化总结 → 闭环逻辑拆解 → 飞书语音播报

## 触发条件

大Joe 发来一个 URL（公众号、网页、文章等），或明确说"帮我读一下这个链接""消化一下这篇文章"。

## 完整流程

### Step 1 — 内容提取

优先级：
1. `tavily_extract`（处理 JS 渲染页面、公众号效果好）
2. `web_fetch`（轻量提取，备用）

- 公众号链接（mp.weixin.qq.com）用 tavily_extract + extract_depth=advanced
- 如果提取失败，尝试备用方案
- 明确失败原因，不瞎编

### Step 2 — 结构化总结

按以下格式输出（文字版，发给大Joe）：

```
🔑 核心观点
（一句话，不超过30字）

📝 内容摘要
（200-500字，把文章核心讲清楚）

🔄 闭环逻辑
（借鉴 closed-loop-logic-extraction 方法论，精简应用：
 - 原始概念：关键概念是什么
 - 基本关系：概念怎么连接
 - 闭环条件：逻辑怎么跑通
 用最精简方式说清核心逻辑引擎）

📚 学习要点
（3-5条可带走的知识点）

💡 William的观点
（独立判断：同意/不同意/补充思考）
```

### Step 3 — 生成 TTS 语音

语音脚本要求：
- 800-1500字（约3-5分钟）
- 口语化，像播客一样自然
- 包含：核心观点 → 内容摘要 → 闭环逻辑 → William的观点
- 不念格式符号，用自然过渡语
- 结尾："以上就是这篇文章的消化，我是William，下次见。"

技术实现（Edge TTS）：
```bash
mkdir -p /tmp/link-digest
node -e "
const { EdgeTTS } = require('~/.npm-global/lib/node_modules/openclaw/node_modules/node-edge-tts/dist/edge-tts.js');
const tts = new EdgeTTS({ voice: 'zh-CN-XiaoxiaoNeural' });
tts.ttsPromise(\`脚本内容\`, '/tmp/link-digest/voice.mp3')
  .then(() => console.log('ok'))
  .catch(e => console.error(e));
"
```

### Step 4 — 飞书语音发送

```bash
# 1. 获取 token
cd ~/.openclaw/skills/feishu-app-full && TOKEN=$(./scripts/get_token.sh)

# 2. 上传音频（file_type 必须是 opus）
curl -s -X POST "https://open.feishu.cn/open-apis/im/v1/files" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@/tmp/link-digest/voice.mp3;type=audio/mpeg" \
  -F "file_type=opus" \
  -F "file_name=link-digest.mp3"

# 3. 发送语音消息
curl -s -X POST "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "receive_id": "ou_1e5b7e25d7eb51132077cd86917c82b5",
    "msg_type": "audio",
    "content": "{\"file_key\":\"FILE_KEY\"}"
  }'
```

### Step 5 — 文字总结同步发送

文字版总结通过飞书文本消息一并发送。

## 闭环逻辑精简应用

借鉴 `closed-loop-logic-extraction` skill，但做精简：
- **不是**拆一个领域的完整闭环（那需要五步组合拳）
- **而是**拆这篇文章的核心论点逻辑链
- 精简三步：
  1. **原始概念**：文章里哪几个概念是不能再拆的底？
  2. **基本关系**：这些概念怎么连？谁导致谁？
  3. **闭环条件**：什么情况下这个逻辑跑通了？

## 注意事项

1. 大Joe在飞书直接发链接即触发，不需要特定命令词
2. 语音用 `zh-CN-XiaoxiaoNeural` 声音
3. 公众号用 advanced 提取模式
4. 大Joe的 open_id: `ou_1e5b7e25d7eb51132077cd86917c82b5`

---
**创建者**: William | **创建时间**: 2026-07-13
