# 备选软件：Mingle——把智能体接进现有聊天软件的本地桥

> 分类：技术方案与参考｜标签：Mingle、备选软件、聊天接入、微信、本地运行、DSH｜资料库条目 id：39｜更新：2026-12-01

【整理信息】
来源：2026-12-01 用户投递 GitHub 链接，指定“也作为备用软件”；星栖查阅仓库 README 后整理
状态：备选软件，未试用
关联：DSH 与 AstrBot 的参考价值；云端与客户端运行架构
仓库：https://github.com/earayu/Mingle（MIT，2026-11-11 建仓，迭代活跃）
整理日期：2026-12-01

———

它是什么：

Mingle 把你已有的智能体接进你日常用的聊天软件里，在你自己的机器上运行，没有服务器、没有账号、没有遥测。

* 一个智能体、所有聊天软件、同一份记忆：同一个 agent 同时在飞书工作群、微信家庭群和 Discord 里，共用一份 MEMORY.md；在微信里问它“今早飞书里团队定了什么”也能答。
* 智能体有名字、角色和自己的家目录，家里放 ROLE.md、MEMORY.md 和 notes/；驱动它的是你已经在用的编程智能体框架（harness），Mingle 不另加模型、不另收费。
* 它干活时不耽误回消息，长任务在话题线程里汇报进度；主人可用 /stop 叫停。

支持范围：

* 聊天软件：微信、企业微信、飞书、钉钉、QQ、Slack、Discord、Telegram、iMessage（Mac 上），另可接 GitHub issues/PR。
* 驱动框架：Claude Code、Codex、Cursor、OpenCode、Kimi Code、Qwen Code、DeepSeek Harness（DSH）等，经 OAR 接入。
* 系统：macOS、Windows、Linux。

为什么列为备选（与用户的关联）：

1. 它是“聊天接入层”的备选：用户现在把星溯接进微信走的是 DSH 里的 ClawBot 类插件、把星栖接进微信走的是 iLink 桥；Mingle 是同一层问题的另一个现成答案，且原生支持 DSH 作为驱动框架。
2. 与用户“几个 AI 进同一个聊天、共用记忆”的设想同向：它主打一个 agent 跨多个聊天软件、共享一份记忆文件。
3. 本地优先、无云端桥，符合用户对隐私和风险隔离的偏好；agent 的家目录用 ROLE.md / MEMORY.md 这类纯文本文件存身份与记忆，与拾己文件化 Soul/Memory 的思路相通。

注意事项：

* 仍属早期开发：核心链路在 Claude Code、Codex、OpenCode、Kimi Code 上跑通；聊天软件里只有飞书在真实租户验证过，其余是按 API 和测试验证的。
* 它跑在用户自己的机器上——电脑关机，通道即断，与现有 DSH 路线同一个限制。
* 定位是备选，未经试用；真要启用前需先小规模验证微信通道的稳定性与合规风险。
