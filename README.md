# 加密与股市简报（通用方法）

这是一套可复用的方法：写加密市场（最优先）、美股和港股的每日早报与晚报；在讨论热度明显上升或出现重大突发时，先分析再提醒；第二天对照盘面复盘判断。

**不绑定任何一家助手。** 用 ChatGPT、Gemini、Claude，或任意能粘贴自定义说明的助手都可以。Grok Bot 只是可选路径之一。

本仓库只有方法说明、入门设置和可移植的日程规格。不含账号、密钥、个人邮箱，也不含任何即时通讯工具的接入方式。以上内容仅供参考，不构成投资建议。

## 里面有什么

- `skills/加密与股市简报与复盘/SKILL.md`：完整写作、分析、记录判断、次日复盘，以及每天检查这套方法本身的规范。
- `skills/getting-started/SKILL.md`：第一次对话的设置流程（称呼、时区、是否覆盖港股、语言、是否用 Gmail + Google 快讯收重大新闻）。
- `routines/`：四份可移植日程规格（早报、晚报、公开讨论热度检查、Gmail 重大突发提醒）。时间为示例默认值，按你的时区和套餐能力调整。

## 通用用法（任何助手）

1. 把 `skills/加密与股市简报与复盘/SKILL.md` 的正文放进该助手的自定义说明、项目说明、Skill/Gem，或每次开聊时粘贴一次。
2. 第一次对话按 `skills/getting-started/SKILL.md` 逐项确认设置。
3. 有定时能力就按 `routines/` 建任务；没有就到点手动把对应提示词发给助手。
4. 在本地建一个日志目录（示例名 `market-review-log/`），放 `calls.jsonl`、`lessons.md`、`skill-reviews.md`。不要把真实日志或密钥提交进本仓库。
5. 默认只在当前对话送达完整简报。只有你主动提出第二个渠道时，再另发纯文本副本；失败要说清楚，不要隐瞒。

改进方法或调整日程前，先征得你同意，不要让助手自行改规则。

## 按助手怎么装

产品菜单会变。以下步骤按 2026 年 12 月官方帮助中心核对过；若界面不同，以产品内当前说明为准。

### ChatGPT（OpenAI）

1. 侧边栏新建 **Project**，打开项目右上角 `•••` → **Project settings**，把核心技能正文贴进 **Instructions**；也可上传本仓库的 skill 文件作参考。项目说明只作用于该项目内对话，并会覆盖全局自定义说明。
2. （可选）全局 **Settings → Personalization → Custom instructions** 也可放精简版，但更推荐用 Project，避免污染其它聊天。
3. 定时：侧边栏打开 **Scheduled** → **New task**，或在对话里让 ChatGPT 创建任务，把 `routines/` 里对应提示词贴进去。注意：
   - 免费档通常只能约每天一次，且是「上午/下午/晚上」这类大致时段，不一定卡到整点。
   - 付费档才支持更精确时间和更高频（官方文档写到最高约每小时一次）。
   - 用 Gmail 发件人触发的任务属于事件触发任务，需符合账户资格，并在 **Settings → Plugins** 连接 Gmail；免费档一般不能建这类事件任务。
   - 在 Project 里建的定时任务，**读不到** 该 Project 里上传的文件；把完整提示词直接写进任务说明更稳妥。
4. Custom GPT 预计于 2026-12-11 退役（部分企业工作区可能更晚），长期更建议用 Project，而不是新建 Custom GPT。

官方参考：[Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)、[Scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt)、[Custom instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)。

### Gemini（Google）

1. 打开 [gemini.google.com](https://gemini.google.com) → 侧边栏 **Customize → Skills**。可 **Create manually** 粘贴核心技能，或 **Upload** 含 `SKILL.md` 的文件夹。Gemini 正把旧版 Gems 迁到 Skills（个人账号约 2026-11 起只读、12 月移除），新装请直接用 Skills。
2. 定时：对话下方点 **Task**，或侧边栏 **Scheduled**，把 `routines/` 提示词写成任务说明，并点名要用的 skill（输入 `/` 选技能）。
   - 无订阅或 Google AI Plus：大约每天一次，落在夜间/白天/晚上这类时段窗口。
   - Google AI Pro / Ultra：可按具体钟点，并可设每小时；也可用 **Gmail monitor** 在收到符合过滤条件的邮件时跑任务（适合 Google 快讯）。
   - 任务功能目前面向个人 Google 账号，且帮助文档写明暂不覆盖部分地区（含欧洲经济区、英国、尼日利亚、瑞士等）；工作或学校账号也可能暂不可用。不可用就改为手动到点运行。
3. 重大突发：连接 Gmail 后，用「发件人为 `googlealerts-noreply@google.com`」一类过滤条件建 Gmail monitor；或没有 monitor 时，到点自己把快讯贴给 Gemini。

官方参考：[Create skills](https://support.google.com/gemini/answer/17094296)、[Task schedules](https://support.google.com/gemini/answer/17094710)、[Manage tasks](https://support.google.com/gemini/answer/17094507)。

### Claude（Anthropic）

1. 新建 **Project**，在项目设置里写入 **Project instructions**（可贴核心技能正文），并上传 skill / routines 文件作上下文。
2. 定时：在付费计划的 Claude Cowork 或新版 Claude 体验中，侧边栏打开 **Scheduled**（或访问 `claude.ai/scheduled-task`），用对话创建或手动填写 `routines/` 提示词。可设每小时、每天、工作日等。免费聊天若没有 Scheduled，就手动到点运行。
3. 建议把日程建在放了本方法说明的那个 Project 里，这样每次运行能带上同一套规则。

官方参考：[What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)、[Schedule recurring tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)。

### 其它助手 / 纯手动

把核心技能贴进该产品的「系统提示 / 自定义指令 / 角色设定」。没有可靠无人值守定时时：早上约 7:00 前、晚上约 23:00 前，把 `routines/morning-brief.md` 或 `evening-brief.md` 的提示词发给助手即可。热度检查与突发提醒同理，能自动化就自动化，不能就降频手动做。

### Grok Bot（可选）

若你用的是带 Skills / Routines 的 Grok Bot：把 `skills/` 两个技能加入机器人，再按 `routines/` 建日程即可。路径与其它助手相同，只是载体不同。

## Google 快讯（与助手无关的输入）

重大突发路径建议配合 [Google 快讯](https://www.google.com/alerts)：选「即时」「新闻」「邮件」「仅最佳结果」。发件人是 `googlealerts-noreply@google.com`。自行设置关注词（黑客攻击、熔断、紧急利率决议、可能影响加密资产安全的重大科技进展等），并确认这些邮件不进垃圾箱。助手侧是否能自动读信，取决于该产品是否支持 Gmail 连接或邮件监控。
