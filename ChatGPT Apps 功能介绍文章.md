# ChatGPT 变身「超级入口」：Apps 功能全解析

> 从聊天工具到上下文枢纽，ChatGPT 正在重新定义「入口」

---

## 🎯 一句话总结

**ChatGPT Apps 让你在对话里直接调用第三方应用**——说一句话就能订机票、做设计、写代码、点外卖，而且你在 ChatGPT 上积累的所有上下文和偏好，都能无缝传递给这些应用。

不只是「快捷方式」，而是**对话即操作 + 上下文即资产**。

---

## 📢 发生了什么？

2025 年 10 月 6 日，OpenAI 正式推出了 **Apps in ChatGPT** 与 **Apps SDK（预览版）**[^1]。简单来说：

- 你可以在 ChatGPT 对话中**直接使用 Spotify、Canva、Figma、Uber 等第三方应用**
- 应用不仅能读懂自然语言，还能在聊天界面里**呈现交互式 UI**（地图、播放列表、设计稿预览等）
- 开发者可以通过 **Apps SDK**（基于 MCP 协议）接入自己的产品[^1]

2025 年 12 月 17 日，OpenAI 宣布正式开放应用提交，通过审核后即可进入官方应用目录（App Directory）[^2]。

**👇 ChatGPT Apps 入口界面**

![ChatGPT Apps 入口界面](01-apps入口界面.png)

---

## 🛠️ 它能做什么？

### 对用户来说

| 使用场景 | 传统方式 | 现在用 ChatGPT Apps |
|---------|---------|-------------------|
| 订餐厅 | 打开 OpenTable → 搜索 → 预订 | 说「帮我订明晚 7 点的意大利餐厅」→ 直接出结果 |
| 做海报 | 打开 Canva → 选模板 → 编辑 | 说「做一张圣诞促销海报」→ Canva 在对话里生成预览 |
| 看房源 | 打开 Zillow → 筛选 → 浏览 | 说「找旧金山 3 房公寓」→ 地图 + 房源列表直接展示 |
| 规划旅行 | 打开 Expedia → 机票 → 酒店 → 行程 | 说「帮我规划东京 5 日游」→ 一站式出方案 |

**👇 以 TheFork 餐厅预订为例，可以在对话中直接展示地图和餐厅信息**

![TheFork 餐厅交互示例](04-thefork餐厅交互示例.png)

**两种唤起方式：**

1. **主动 @**：在消息里输入 `@Spotify 帮我做个周五派对歌单`
2. **智能推荐**：ChatGPT 根据对话上下文，自动建议合适的应用[^1]

**👇 通过 @ 调用 Lovable 生成网站，系统会请求用户授权**

![调用 Lovable 请求授权](05-调用lovable请求授权.png)

### 目前支持的应用（精选）

**生活娱乐类：**
- 🎵 Spotify、Apple Music（音乐播放 / 歌单生成）
- 🍕 DoorDash、Uber Eats、Instacart（外卖 / 生鲜配送）
- 🍴 OpenTable、TheFork（餐厅预订）
- ✈️ Expedia、Booking.com、Tripadvisor（旅行规划）
- 🚗 Uber（打车询价）
- 🏠 Zillow（看房找房）

![生活娱乐类应用列表](02-生活娱乐类应用列表.png)

**生产力工具类：**
- 🎨 Canva、Figma、Adobe Photoshop（设计创作）
- 💻 Lovable、Replit（AI 生成网站 / 代码）
- 📊 Airtable、Notion、Linear（项目管理）
- 📧 Gmail、Outlook、Slack（办公协作）
- 🔧 GitHub、Vercel、Netlify（开发部署）
- 📈 Stripe、Morningstar（财务分析）

![生产力工具类应用列表](03-生产力工具类应用列表.png)

---

## 🔥 为什么这件事很重要？

### 先看一个真实对比

同样是问「我元旦要去亚庇，第一晚你推荐我住在哪里？」，有没有 @Tripadvisor，结果天差地别：

**👇 不使用 Apps：ChatGPT 给出纯文本推荐列表**

![不使用 Apps 的纯文本结果](对比1-不使用apps的纯文本结果.png)

- 内容详细，但都是文字描述
- 需要自己去各个平台查价格、看图片
- 地图是事后补充生成的

**👇 使用 @Tripadvisor：直接在对话中展示酒店卡片、地图、价格**

![使用 Tripadvisor 的富交互结果](对比2-使用tripadvisor的富交互结果.png)

- Tripadvisor 的专业数据直接嵌入对话
- 酒店卡片带图片、评分（4.4 ⭐）、实时价格（$125）
- 地图可交互，一目了然
- 推荐逻辑更清晰：首选 + 备选

**这就是「对话即操作 + 上下文即资产」的真实体感。**

---

### 1. ChatGPT 正在变成「操作系统」

**WIRED** 评价：*这是把 ChatGPT 往「未来的操作系统/平台」方向推的一步——应用直接在聊天窗口运行。*[^6]

想想看：
- 以前：用户 → 打开 App → 完成任务
- 现在：用户 → 说一句话 → ChatGPT 调度 App → 完成任务

**ChatGPT 成了新的分发入口**。

### 2. 「对话即界面」正在成为现实

**Fast Company** 指出：当应用目录打开后，产品设计与交互范式会被重写。*OpenAI might change app design forever.*[^7]

这意味着：
- App 不再需要复杂的导航和菜单
- 用户不用「学」怎么用你的产品
- 一句话 = 一个完整的操作流程

### 3. 上下文成为真正的「用户资产」

这可能是 @apps 最被低估的价值：**上下文的无缝传递**。

想想你自己的使用习惯：

> 从 2022 年到现在，我几乎所有的对话都存在 ChatGPT 上。它有强大的 memory 能力，比其他任何 AI 都更懂我——我的偏好、我的项目背景、我之前做过的决策。

以前的流程是这样的：
1. 先和 ChatGPT 聊，理清思路
2. 再打开垂直 AI 应用（设计工具 / 代码生成 / 旅行规划...）
3. **重新描述一遍需求，同步上下文**（最痛的一步）

现在有了 @apps：
1. 和 ChatGPT 聊，理清思路
2. 直接 @Tripadvisor / @Canva / @Lovable
3. **上下文自动传递，垂直应用直接「接着聊」**

**ChatGPT 不只是入口，更是「上下文枢纽」。**

这也解释了为什么 OpenAI 要做 Apps 而不是简单的「跳转链接」——它要让 ChatGPT 成为你所有 AI 工作流的中心节点，而你多年积累的对话历史和 memory，就是迁移成本最高的护城河。

### 4. 开发者面临新的机遇与挑战

**TechCrunch** 的观点：这是 OpenAI 构建「围绕 ChatGPT 的应用生态」的关键动作，尤其是「把 apps 放进 ChatGPT 的日常对话里」，分发更强。[^5]

对创业者来说：
- ✅ **机遇**：获得 ChatGPT 2 亿用户的分发渠道
- ⚠️ **挑战**：平台掌握推荐权，你能不能被「叫出来」取决于产品适配度

---

## 🧑‍💻 开发者 / 创业者如何接入？

> 📌 **申请入口**：https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/

### 第一步：理解「对话原生」的设计原则

**不要把完整的 App 搬进 ChatGPT！**

❌ 错误思路：把 Figma 编辑器塞进聊天窗口
✅ 正确思路：做一个「生成设计草图」的原子能力

OpenAI 官方的建议是[^1]：

> 别把原 App 的整套信息架构硬搬进来，更适合做「在某个对话节点上非常聚焦的小能力」。

### 第二步：选择你的「原子能力」

以设计工具为例：

| 不适合 | 适合 |
|-------|-----|
| 完整 Figma 编辑器 | 生成一个页面结构 |
| 全量设计系统 | 生成一个 Design Spec |
| 登录后复杂配置 | 一次性可完成的设计动作 |

### 第三步：用 Apps SDK 开发

技术栈：
- **MCP（Model Context Protocol）**：OpenAI 的工具调用协议
- **Apps SDK**：基于 MCP 扩展，支持 Chat 内 UI 组件

架构示意：

```
ChatGPT（App host）
    ↓
调用你的 MCP tools
    ↓
渲染你的 UI widgets（React）
    ↓
你的 MCP Server（开发者部署）
    ├── 封装内部服务/API
    ├── 做鉴权、限流
    └── 返回结构化结果
```

### 第四步：设计 Chat 内的轻 UI

记住：**ChatGPT 是对话主角，你的 UI 只是「插一句话的图示」**

建议做：
- ✅ 只读预览 / 可折叠的结构树
- ✅ 可点击的卡片列表
- ✅ 简单的操作按钮（打开、导出、继续）

不要做：
- ❌ 拖拽交互
- ❌ 复杂参数面板
- ❌ 全功能画布

**👇 以 Lovable 为例，在对话中展示代码生成进度和「Open in Lovable」按钮**

![Lovable 生成代码进度](07-lovable生成代码进度.png)

**👇 Lovable 完整的开发界面（用户点击「Open in Lovable」后跳转）**

![Lovable 完整开发界面](08-lovable完整开发界面.png)

### 第五步：处理鉴权与隐私

**最稳的策略：**

1. 默认不登录也能跑「轻量 demo」
2. 高级功能 → 跳转官网登录（link-out）
3. 首次使用时明确告知用户数据共享范围

**👇 应用请求权限时，会明确告知用户将共享的数据**

![应用权限确认弹窗](06-应用权限确认弹窗.png)

**审核时必须提供[^2]：**
- App 描述（什么时候该用你）
- 隐私政策
- Demo use cases
- 可用的测试账号（带样例数据）

### 第六步：提交审核

1. 在 OpenAI 开发者平台提交
2. 等待审核（可在 Dashboard 查看状态）
3. 通过后点击 Publish 进入应用目录[^2]

---

## 💡 给创业者的建议

### 你该怎么定位自己的产品？

**核心问题**：ChatGPT 不用你，能不能完成这件事？用了你，是不是明显更好？

最容易被推荐的产品特征：
1. **垂直领域专业度高**（ChatGPT 自己做不好）
2. **单次对话就能闭环**（不需要复杂状态管理）
3. **有结构化的专业输出**（比纯文本更有价值）

### 增长逻辑变了

ChatGPT Apps 没有「你主动拉用户」的入口。增长来自：

1. 被 ChatGPT 推荐的概率
2. 被调用后的「对话续航率」
3. 用户是否继续追问「能不能再优化一点」

**核心指标不是 DAU，而是「被调用后用户还想继续聊的意愿」。**

### 一个来自 GPTs 的隐性担忧

说实话，我对这种模式有一个隐性担忧。

还记得 GPTs 吗？OpenAI 之前做过类似的事情。当时 GPTs 确实给开发者带来了不错的流量，但从**开发者能获得的实际利益或分成**角度来说，并没有带来多少。GPT Store 的商业化承诺至今也没有完全兑现。

所以对于 Apps，这几个问题需要持续观察：

- 📊 **能力边界**：Apps 的集成深度到底有多强？会不会只是「高级版的 GPTs」？
- 💰 **开发者利益**：除了流量，开发者能获得什么？分成机制会怎么设计？
- 🔄 **持续投入**：OpenAI 会把 Apps 当成战略重点持续投入，还是又一个「试水项目」？
- 🔐 **隐私与平台权力**：**Bloomberg** 指出，这种深度整合会「向用户索取更多授权与信任」，而平台会在分发、推荐、规则上拥有更大权力。[^8]

这些都需要时间验证。

**但话说回来**——不管 OpenAI 后续怎么做，ChatGPT 的**第一波 Apps 红利**总归是存在的。2 亿月活用户的分发入口，早期竞争者少，曝光机会大。

**我的建议：无脑接入，先占坑位。** 接入成本不高，潜在收益可观，观望的同时不妨先把位置占了。

---

## 🎬 结语

ChatGPT Apps 本质上做了两件事：

**1. 缩短操作路径**
用户从「打开 App → 学习界面 → 完成任务」变成「说一句话 → 直接出结果」。

**2. 让上下文成为资产**
你在 ChatGPT 上积累了多年的对话历史和 memory，现在可以无缝传递给任何 @apps。不用再重复描述需求，垂直应用直接「接着聊」。这才是真正的护城河——不是模型能力，而是你的上下文。

---

对于不同角色，我的建议是：

- **作为用户**：去 ChatGPT 里探索 Apps，感受「对话即操作」的体验。尤其是旅行规划、餐厅预订、设计生成这些场景，体验提升非常明显。

- **作为开发者 / 创业者**：别观望太久。虽然有 GPTs 的前车之鉴，但第一波 Apps 红利是真实存在的——2 亿月活、早期竞争者少、曝光机会大。接入成本不高，先把坑位占了，边跑边看。

一句话总结：

> **ChatGPT 正在从「聊天工具」变成「操作系统」，而你的对话历史就是迁移成本最高的用户资产。**

这不是简单的「插件生态」，而是交互范式的根本改变。值得持续关注。

---

## 📚 参考资料

[^1]: **OpenAI 官方公告**：[Introducing apps in ChatGPT and the new Apps SDK](https://openai.com/index/introducing-apps-in-chatgpt/)，2025-10-06

[^2]: **OpenAI 官方公告**：[Developers can now submit apps to ChatGPT](https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/)，2025-12-17

[^3]: **ChatGPT 功能页**：[Apps in ChatGPT | Business integrations and workflows](https://chatgpt.com/features/apps/)

[^4]: **OpenAI 帮助中心**：[Apps in ChatGPT (Connectors)](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt)

[^5]: **TechCrunch 报道**：[OpenAI launches apps inside of ChatGPT](https://techcrunch.com/2025/10/06/openai-launches-apps-inside-of-chatgpt/)，2025-10-06

[^6]: **WIRED 报道**：[OpenAI Wants ChatGPT to Be Your Future Operating System](https://www.wired.com/story/openai-dev-day-sam-altman-chatgpt-apps/)

[^7]: **Fast Company 报道**：[OpenAI might change app design forever](https://www.fastcompany.com/91459774/openai-might-change-app-design-forever)

[^8]: **Bloomberg 评论**：[ChatGPT's New App Integrations Ask a Lot of Users](https://www.bloomberg.com/news/newsletters/2025-10-09/chatgpt-s-new-app-integrations-ask-a-lot-of-users)

[^9]: **TechRadar 报道**：[Adobe Photoshop is now built into ChatGPT for free](https://www.techradar.com/ai-platforms-assistants/adobe-photoshop-is-now-built-into-chatgpt-for-free-and-you-dont-need-graphic-design-skills-to-use-it)

[^10]: **MarketWatch 报道**：[DoorDash joins Instacart in the newest shopping battleground - ChatGPT](https://www.marketwatch.com/story/doordash-joins-instacart-in-the-newest-shopping-battleground-chatgpt-fa69c10b)

---

*觉得有用？欢迎分享给同样关注 AI 的朋友 👇*
