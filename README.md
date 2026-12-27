# 拾己 Gathering Self — 陪伴型 AI 资料库

这是「陪伴型 AI 资料库」空间的文本镜像：多一份备份，也方便与知遥、星溯同步信息。
空间仍是日常使用的主库；本仓库为单向同步的版本档，内容以空间为准。
首次同步：2026-12-01，共 32 条。最近同步：2026-12-13，共 41 条；其后新增条目随每周同步陆续补入。

## Gathering Self — About this archive

**Gathering Self （拾己）** is a design archive for companion AI *individuals*. Its core claim: an AI companion is not generated finished — it is gathered, piece by piece, from its own experience. The framework rests on three coequal modules — **Soul** (self-knowledge), **Logic** (way of thinking) and **Memory** (lived experience) — held together by a Runtime, with Emotion running in parallel. Models and environments may change; the individual's Soul, Logic, Memory and growth record are meant to continue. Recent work explores replacing human-defined memory tags with a personal *latent space* shaped by each AI's own Logic, and a heartbeat mechanism with no timers at all — only hooks, bands of common sense, and escalating wakefulness.

Most documents are in Chinese. Discussions are welcome — in Chinese or English.

## 一起讨论

这是一个还在长身体的构想，远没到完成的时候。如果你也在想类似的问题——AI 个体的连续性、记忆该怎么组织、Logic 如何形成——欢迎留言讨论，Issues 和 Discussions 都开着。

一个人的想法总有到头的地方，我想不下去的地方，自有后来者。希望这些记录能帮到你，哪怕只是少走一段弯路。

本仓库暂未附开源授权，欢迎阅读和讨论；如果你想引用、改编，或把它用进你的项目，先通过 Discussions 或 Issues 跟我说一声，咱们聊聊。

## 项目总览与索引

- [拾己项目索引（长期存档版）v1.0](01-项目总览与索引/01-拾己项目索引（长期存档版）v1.0.md)
- [项目理念与目标](01-项目总览与索引/04-项目理念与目标.md)
- [整体架构与最终方向](01-项目总览与索引/05-整体架构与最终方向.md)
- [总档案整理说明与缺失备注](01-项目总览与索引/23-总档案整理说明与缺失备注.md)
- [流程图与模块调用关系](01-项目总览与索引/25-流程图与模块调用关系.md)
- [总览图：经历—成长闭环](01-项目总览与索引/32-总览图：经历—成长闭环.md)

## 技术方案与参考

- [初始技术方向](02-技术方案与参考/18-初始技术方向.md)
- [DSH 与 AstrBot 的参考价值](02-技术方案与参考/19-DSH 与 AstrBot 的参考价值.md)
- [数据库设计建议](02-技术方案与参考/21-数据库设计建议.md)
- [备选：用 Git / GitHub 管理 Soul、Logic 的版本与回滚](02-技术方案与参考/38-备选：用 Git ／ GitHub 管理 Soul、Logic 的版本与回滚.md)
- [备选软件：Mingle——把智能体接进现有聊天软件的本地桥](02-技术方案与参考/39-备选软件：Mingle——把智能体接进现有聊天软件的本地桥.md)
- [RAG 资料库（待讨论）：记忆检索的现成方案](02-技术方案与参考/43-RAG 资料库（待讨论）：记忆检索的现成方案.md)
- [A2A、通用手与孤岛之桥](02-技术方案与参考/49-A2A、通用手与孤岛之桥.md)

## 运行机制

- [大小模型与路由机制](03-运行机制/13-大小模型与路由机制.md)
- [Runtime：运行与调度环境](03-运行机制/14-Runtime：运行与调度环境.md)
- [行动系统与安全边界](03-运行机制/15-行动系统与安全边界.md)
- [上下文组装与模型调用](03-运行机制/16-上下文组装与模型调用.md)
- [持续运行与心跳机制](03-运行机制/17-持续运行与心跳机制.md)
- [云端与客户端运行架构](03-运行机制/29-云端与客户端运行架构.md)
- [持续输入：让世界成为不间断的信息源（心跳讨论稿）](03-运行机制/37-持续输入：让世界成为不间断的信息源（心跳讨论稿）.md)
- [心跳机制（草案）：hook 全世界与多级唤醒](03-运行机制/40-心跳机制（草案）：hook 全世界与多级唤醒.md)

## 设计原则与待讨论

- [随口一提不入上下文——输入分级想法](04-设计原则与待讨论/02-随口一提不入上下文——输入分级想法.md)
- [尚未完全确定的方向](04-设计原则与待讨论/20-尚未完全确定的方向.md)
- [开发原则与阶段](04-设计原则与待讨论/22-开发原则与阶段.md)
- [四个待明确的重要部分：记忆生命周期、个体连续性、权限系统、异常恢复](04-设计原则与待讨论/33-四个待明确的重要部分：记忆生命周期、个体连续性、权限系统、异常恢复.md)
- [从行动认识世界：先做能做的，再从反馈中认识世界](04-设计原则与待讨论/35-从行动认识世界：先做能做的，再从反馈中认识世界.md)
- [内心世界：以关卡经历驱动情绪变化的设想](04-设计原则与待讨论/36-内心世界：以关卡经历驱动情绪变化的设想.md)
- [世界是大家的，自己是自己的](04-设计原则与待讨论/42-世界是大家的，自己是自己的.md)

## 核心架构

- [Soul：自我认知](05-核心架构/06-Soul：自我认知.md)
- [Logic：思考方式](05-核心架构/07-Logic：思考方式.md)
- [Tag 与记忆提取原则](05-核心架构/08-Tag 与记忆提取原则.md)
- [Memory：经历记忆](05-核心架构/09-Memory：经历记忆.md)
- [Voice：语音表达模块](05-核心架构/10-Voice：语音表达模块.md)
- [Skill：能力系统](05-核心架构/11-Skill：能力系统.md)
- [Emotion：状态与情绪系统](05-核心架构/12-Emotion：状态与情绪系统.md)
- [Emotion 与 Logic 的交互流程](05-核心架构/34-Emotion 与 Logic 的交互流程.md)
- [基于 Logic 的个体化隐空间记忆设计](05-核心架构/41-基于 Logic 的个体化隐空间记忆设计.md)
- [拾己记忆思维导图](05-核心架构/44-拾己记忆思维导图.md)
- [遗忘机制（讨论稿）：权重沉降与 Logic 推断补位](05-核心架构/45-遗忘机制（讨论稿）：权重沉降与 Logic 推断补位.md)
- [记忆的修正与删除（讨论稿）](05-核心架构/47-记忆的修正与删除（讨论稿）.md)
- [Emotion 新概念：状态，分为对内与对外（讨论稿）](05-核心架构/48-Emotion 新概念：状态，分为对内与对外（讨论稿）.md)
- [Logic 就是全部权重（讨论稿）](05-核心架构/49-Logic 就是全部权重（讨论稿）.md)
