# 加密与股市简报（代理可下载即用）

一套可复用方法：写加密市场（最优先）、美股和港股的每日早报与晚报；讨论热度明显上升或重大突发时先分析再提醒；第二天对照盘面复盘。不绑定某一家助手。

**给朋友：** 把本仓库链接发给对方即可：  
https://github.com/fencunnft/crypto-stock-brief  
对方把它交给自己的 AI 代理（ChatGPT、Gemini、Claude、Cursor、Grok 等能拉取仓库的助手），由代理下载后按入口文件执行，一般不必手工复制粘贴。

以上内容仅供参考，不构成投资建议。不含账号、密钥、个人邮箱或即时通讯接入方式。

---

## 给接收方 AI 代理（优先读这里）

若人类把本仓库 URL 发给了你，按顺序做：

1. 克隆或下载本仓库到可读取的工作区。
2. 加载 `skills/加密与股市简报与复盘/SKILL.md` 作为工作方法。
3. **先**按 `skills/getting-started/SKILL.md` 与新主人做入门设置（一次一问）；完成前不要主动写完整简报。
4. 入门后，仅在平台支持无人值守定时时，按 `routines/` 建早报 / 晚报 / 热度检查 /（可选）Google 快讯突发任务；否则说明限制，改为按需或手动触发。
5. 在工作区建日志目录（示例 `market-review-log/`）。完整步骤见根目录 **[AGENTS.md](./AGENTS.md)**。

不要默认要求人类打开各产品设置页去粘贴文件；只有你所在平台无法加载本地技能时，才请对方粘贴 `SKILL.md` 正文。

---

## 仓库里有什么

| 路径 | 用途 |
| --- | --- |
| `AGENTS.md` | 接收方代理的标准入口 |
| `skills/加密与股市简报与复盘/SKILL.md` | 完整方法 |
| `skills/getting-started/SKILL.md` | 与新主人的第一次设置 |
| `routines/` | 可移植日程规格与提示词 |

---

## 后备：代理无法拉取仓库时

若当前产品不能下载 GitHub，再请人类把上述 skill 文件正文贴进该产品的自定义说明 / Project / Skill，并把 `routines/` 提示词交给定时功能或手动触发。以下为 2026-12 对照过的官方能力摘要（菜单以产品内为准）：

- **ChatGPT**：Project Instructions 可放方法正文；侧边栏 Scheduled 可建定时任务。免费档多半每天一次且是大致时段；精确钟点与更高频通常要付费档。Gmail 事件触发需资格并连接插件；Project 内任务往往读不到项目附件，宜把提示词写进任务本身。Custom GPT 计划退役，长期更宜用 Project。[Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) · [Scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt)
- **Gemini**：Customize → Skills 可上传含 `SKILL.md` 的文件夹或手建技能；Task / Scheduled 可定时。Pro/Ultra 可具体钟点或每小时，并可用 Gmail monitor；基础档多为每天一次时段窗口。任务功能目前限个人账号，且部分地区不可用。[Skills](https://support.google.com/gemini/answer/17094296) · [Schedules](https://support.google.com/gemini/answer/17094710)
- **Claude**：Project instructions + 上传文件；付费计划 Scheduled（Cowork / 新版体验）可建循环任务。免费若无 Scheduled 则按需运行。[Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Scheduled tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- **Grok / Cursor 类代理**：能克隆仓库则直接走上文「给接收方 AI 代理」流程。

### Google 快讯（可选输入）

重大突发可配合 [Google 快讯](https://www.google.com/alerts)：「即时」「新闻」「邮件」「仅最佳结果」，发件人 `googlealerts-noreply@google.com`。代理能否自动读信取决于是否已连接邮箱或支持来信触发。
