---
name: ai-news-aggregator
description: 通过多维度分层搜索策略，从多个来源聚合 AI 领域的最新动态
---

# AI News Aggregator - 智能AI新闻聚合工具

## 简介

高效获取AI新闻的标准化流程。通过**多维度分层搜索策略**，从多个来源聚合AI领域的最新动态。

**核心原则**：不要只搜"AI news today"，泛搜索会系统性遗漏社区级病毒传播现象。必须用多维度、分层搜索。

## 何时使用

当用户询问类似以下问题时使用：
- "今天有什么AI新闻？"
- "最近AI圈发生了什么？"
- "总结一下这周的AI动态"
- "AI领域最近有什么新消息？"

## 搜索工具箱

### 可用工具（已验证）

| 工具 | 状态 | 说明 |
|------|------|------|
| **百度搜索** | ✅ 可用 | 主要搜索工具，无访问限制 |
| **36kr AI新闻** | ✅ 可用 | 中文科技媒体AI新闻专题 |
| **Hacker News** | ✅ 可用 | 英文技术社区AI热门新闻 |

### 备选工具（可能可用）

| 工具 | 状态 | 说明 |
|------|------|------|
| Google搜索 | ⚠️ 尝试 | 可能被拦截，失败则跳过 |
| Bing搜索 | ⚠️ 尝试 | 可能被拦截，失败则跳过 |
| Tavily | ❌ 缺少Key | 需配置 TAVILY_API_KEY |

---

## 多维度搜索策略（核心方法）

### 6个维度，每个维度至少1次搜索

| 维度 | 说明 | 搜索词示例 |
|------|------|-----------|
| **A** | 周报/Newsletter聚合 | "last week in AI"、"AI weekly roundup" |
| **B** | 社区热度/病毒传播 | "viral AI tool"、"AI trending" |
| **C** | 产品发布与模型更新 | "AI model release"、"LLM launch" |
| **D** | 融资与商业 | "AI startup funding"、"AI IPO" |
| **E** | 研究突破 | "AI breakthrough"、"AI paper" |
| **F** | 监管与政策 | "AI regulation"、"AI policy" |

**最少搜索次数**：8次（每个维度至少1次）  
**建议搜索次数**：10-12次（某些维度需要多次）

---

## 标准化执行流程

### Step 1: 尝试 Google/Bing（如失败则跳过）

先尝试每个维度1-2次搜索：

```
# 维度A - 周报
Google: "last week in AI February 2026"
Google: "AI weekly roundup February 2026"

# 维度B - 社区热度
Google: "viral AI tool 2026" site:reddit.com OR site:news.ycombinator.com
Google: "GitHub trending AI" OR "AI open source trending"

# 维度C - 产品发布
Google: "OpenAI OR Anthropic OR Google AI announcement February 2026"

# 维度D - 融资
Google: "AI startup funding February 2026"
```

**如果Google/Bing被拦截**：记录"Google搜索被拦截"，继续下一步，不要卡住

### Step 2: 36kr AI新闻（使用36kr-ai-news skill）

按照 [36kr-ai-news skill](/36kr-ai-news/SKILL.md) 执行：

1. 打开36kr AI新闻页面：`https://www.36kr.com/information/AI/`
2. 提取10-15条AI相关新闻
3. 记录关键信息：标题、链接、摘要
4. 对重要新闻点击获取详情

### Step 3: Hacker News AI新闻（使用hacker-news-ai skill）

按照 [hacker-news-ai skill](/hacker-news-ai/SKILL.md) 执行：

1. 打开HN首页：`https://news.ycombinator.com/`
2. 筛选AI相关热门新闻
3. 对前5条热门新闻点击获取原文详情
4. 提取关键信息

### Step 4: 百度搜索（每个维度都要搜）

每个维度1-2次搜索：

```
# 维度A - 周报/Newsletter
百度搜索: "AI weekly roundup 2026"
百度搜索: "last week in AI" 2026

# 维度B - 社区热度/病毒传播
百度搜索: "AI trending tool agent viral 2026"
百度搜索: "viral AI tool" 2026

# 维度C - 产品发布/模型更新
百度搜索: "AI model release OpenAI Google Anthropic 2026"
百度搜索: "LLM launch" 2026

# 维度D - 融资与商业
百度搜索: "AI funding startup investment 2026"
百度搜索: "AI IPO" 2026

# 维度E - 研究突破
百度搜索: "AI research breakthrough paper sota 2026"
百度搜索: "AI breakthrough" 2026

# 维度F - 监管政策
百度搜索: "AI regulation policy 2026"
百度搜索: "AI law" 2026
```

---

## 完整搜索计划（建议12次）

| 序号 | 维度 | 来源 | 搜索词 |
|:---:|:---:|------|--------|
| 1 | A | 36kr | 36kr AI新闻页面 |
| 2 | B | 36kr | 36kr 热门AI工具/Agent |
| 3 | C | 36kr | 36kr 大模型发布 |
| 4 | D | 36kr | 36kr AI融资 |
| 5 | B | Hacker News | HN首页AI热门 |
| 6 | C | Hacker News | HN Claude/Anthropic |
| 7 | D | Hacker News | HN AI融资 |
| 8 | A | 百度 | "AI weekly roundup 2026" |
| 9 | B | 百度 | "AI trending tool agent viral 2026" |
| 10 | C | 百度 | "AI model release OpenAI Google Anthropic 2026" |
| 11 | D | 百度 | "AI funding startup investment 2026" |
| 12 | E | 百度 | "AI research breakthrough paper sota 2026" |

---

## 热度评估标准

| 信号 | 权重 | 说明 |
|------|------|------|
| 多家媒体报道同一事件 | ⭐⭐⭐ 高 | 3+ 来源 = 确认热点 |
| 社区病毒传播证据 | ⭐⭐⭐ 高 | GitHub star 暴涨、Twitter 刷屏、HN 首页 |
| 来自权威来源（顶会、大厂官宣） | ⭐⭐⭐ 高 | 注意大厂 PR 不等于真热点 |
| 实际用户体验分享 | ⭐⭐ 中 | 有人真的在用 > 只是发布了 |
| 技术突破性/影响范围 | ⭐⭐ 中 | |
| 争议性（安全、伦理讨论） | ⭐⭐ 中 | 争议往往说明影响力大 |
| 时效性（越新越热） | ⭐ 中低 | 辅助排序 |

---

## 标准化输出格式

### 新闻周报模板

```markdown
# 🤖 AI 新闻速递（YYYY-MM-DD）

**来源**: 36kr + Hacker News + 百度搜索（XX次搜索）
**覆盖维度**: A/B/C/D/E/F

---

### ⭐⭐⭐⭐⭐ 热度最高

1. **[新闻标题]**
   > 一句话摘要（不超过50字）
   > 🔗 [来源名称](URL)

### ⭐⭐⭐⭐ 高热度

2. **[新闻标题]**
   > 摘要
   > 🔗 [来源]

### ⭐⭐⭐ 中等热度

3. ...

---

### 📊 本次共收集 XX 条新闻 | 搜索 XX 次 | 覆盖维度：A/B/C/D/E/F | 过滤 X 条重复
```

---

## 去重功能（重要！）

每个新闻应该有唯一标识用于去重。常用方法：

1. **URL去重**：使用新闻原文链接作为唯一ID
2. **标题+日期去重**：组合标题和日期

### 去重执行步骤

**Step 1: 读取历史记录**

```bash
# 读取历史新闻ID列表
cat /Users/chenmengke/.claw/workspace/ai-news-history/history.json
```

**Step 2: 过滤重复新闻**

在收集完所有新闻后，过滤掉已发送的新闻：

- 比较新闻URL或标题
- 已发送过的新闻标记为"重复"，不计入当天报告

**Step 3: 更新历史记录**

报告发送后，将当天新闻ID添加到历史记录：

```bash
# 追加新新闻ID到历史（需要读取现有记录，追加新条目后写回）
# 建议保留最近30天的记录
```

### 历史记录文件格式

```json
{
  "sent_news": [
    {"url": "https://...", "title": "新闻标题", "date": "2026-03-05"},
    {"url": "https://...", "title": "新闻标题", "date": "2026-03-04"}
  ],
  "last_updated": "2026-03-05"
}
```

### 注意事项

- ⚠️ 每天发送报告后必须更新历史记录
- 📝 保留30天历史即可，过期自动清理
- 🔍 去重基于URL精确匹配 + 标题模糊匹配双重校验

---

## 交叉验证与补漏

搜索完成后，检查是否有遗漏：

1. **Newsletter提及但未覆盖的项目** → 专项搜索
2. **同一事件被3+个来源提及** → 深入获取细节
3. **中文和英文媒体热点不同** → 两边都覆盖

---

## 搜索关键词设计原则（反模式）

| ❌ 不要这样搜 | ✅ 应该这样搜 | 原因 |
|---|---|---|
| "AI news today" | "AI weekly roundup" + "viral AI tool" 分开搜 | 泛搜无法覆盖社区现象 |
| "artificial intelligence breaking news" | 按维度分类搜索 | 过于宽泛，返回噪音 |
| 搜索词中加具体年月日 | 用 "this week" "2026" | 日期偏向预测/展望文章 |
| 只搜3次就开始写 | 至少8次，覆盖6个维度 | 3次搜索覆盖率不到30% |

---

## 执行示例

**用户问**：今天有什么AI新闻？

**执行**：
1. 尝试Google搜索（失败则跳过）
2. 36kr AI新闻页面（使用36kr-ai-news skill）
3. Hacker News热门AI（使用hacker-news-ai skill）
4. 百度搜索6维度
5. 交叉验证补漏
6. 按热度排序输出

**输出**：
```
# 🤖 AI 新闻速递（2026-03-05）

### ⭐⭐⭐⭐⭐
1. 阿里Qwen人事大震荡
   > 核心负责人林俊旸突然宣布离职...
   > 🔗 [36kr](url)

2. OpenAI又失大将
   > 前研究副总裁Max Schwarzer转投Anthropic...
   > 🔗 [Hacker News](url)
...
```

---

## 效率提示

1. **Google失败直接跳过**：不要卡住，继续下一步
2. **使用专用skill**：36kr和Hacker News有专门的skill可用
3. **百度是稳定主力**：确保能获取信息
4. **先搜索再输出**：搜索不足8次不要开始写
5. **记得交叉验证**：检查是否有遗漏的重要新闻