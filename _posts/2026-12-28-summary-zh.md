---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 112 条内容中筛选出 10 条重要资讯。

---

**AI 新产品与新玩法**
1. [Sweepy 开源工具清理 AI 编程工具遗留空间](#item-ai-product-1) ⭐️ 8.0/10
2. [开源项目 open-game-skills 上线 195 个游戏 AI 技能包](#item-ai-product-2) ⭐️ 8.0/10
3. [Muse 第三方连接器 Skills 库上线](#item-ai-product-3) ⭐️ 8.0/10
4. [用 6 个 MCP 插件搭出 AI 家庭教师](#item-ai-product-4) ⭐️ 8.0/10
5. [开源工具 Mimvox 实现本地 AI 语音克隆与多语言配音](#item-ai-product-5) ⭐️ 8.0/10

**国内公司与产业动态**
1. [美团推出独立 AI 助手“小美”构建自有入口](#item-cn-industry-1) ⭐️ 8.0/10
2. [MiniMax 宣布语音浏览器操控插件即将上线](#item-cn-industry-2) ⭐️ 8.0/10
3. [智元机器人 12 月 29 日发布具身偶像 NORA](#item-cn-industry-3) ⭐️ 8.0/10

**商业洞察与全球视野**
1. [OpenAI 宣称 AI 证明 BSD 猜想更强形式](#item-biz-insight-1) ⭐️ 10.0/10
2. [AI 视频竞争：对手即客户的商业逻辑](#item-biz-insight-2) ⭐️ 8.0/10

---

## AI 新产品与新玩法

<a id="item-ai-product-1"></a>
### [Sweepy 开源工具清理 AI 编程工具遗留空间](https://github.com/ankit-aglawe/sweepy) ⭐️ 8.0/10

Sweepy 是一款免费开源的跨平台桌面清理工具，支持 macOS、Windows 和 Linux，专为使用 Claude Code、Codex 和 Cursor 等 AI 编程工具的用户设计。它能扫描并回收这些工具遗留的缓存、旧聊天、模型、node\_modules、Docker 数据及遗忘的开发服务器，同时标记明文 API Key 和不安全扩展。工具提供简体中文等 7 种语言，数据全程本地处理，重度 AI 编程用户可直接使用。

telegram · openclaw1024 · 12月27日 04:24

**「背景」** 随着 AI 编程工具（如 Claude Code 和 Cursor）的普及，开发者常面临本地磁盘被大量临时文件、缓存和僵尸进程占用的问题。Sweepy 的 GitHub 仓库已上线，明确将其定位为 AI 编程环境的专用清理工具，解决传统系统清理工具无法识别此类特定开发残留的问题。

**「实用建议」** AI 编程开发者可直接将其作为日常维护工具，特别是那些依赖 Docker 或频繁切换 AI 助手项目的用户；需注意其提供的 MCP 接口仅限 Agent 只读查看状态，实际清理仍需人工勾选确认，避免误删关键项目文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ankit-aglawe/sweepy">GitHub - ankit-aglawe/sweepy: Your AI coding tools, tidied up ...</a></li>
<li><a href="https://github.com/ankit-aglawe/sweepy/tree/main/.github">sweepy/.github at main · ankit-aglawe/sweepy · GitHub</a></li>
<li><a href="https://tools.launchllama.co/products/sweepy">Sweepy – Your AI coding tools, tidied up</a></li>

</ul>
</details>

**标签**: `#AI编程`, `#开发工具`, `#开源软件`, `#效率提升`, `#系统清理`

---

<a id="item-ai-product-2"></a>
### [开源项目 open-game-skills 上线 195 个游戏 AI 技能包](https://github.com/jammyfu/open-game-skills) ⭐️ 8.0/10

开源项目 open-game-skills 已上线 GitHub，整理了 195 个针对游戏开发的 AI 技能包，覆盖战斗手感、角色动画、视觉特效及 Unity、Unreal、Godot 等主流引擎。该工具兼容 Codex、Claude Code、Cursor 和 OpenClaw 等主流 AI 编程助手，用户安装后只需输入自然语言描述需求，AI 即可自动调用对应技能生成代码或逻辑。项目采用 MIT 协议开源免费，仓库内附带格斗、赛车、乒乓球等品类的实际演示效果，但其技能仅描述公开设计原则，不包含任何版权资产或私有源码。

telegram · openclaw1024 · 12月27日 06:11

**「项目背景」** 该项目由 jammyfu 开发，旨在解决 AI 编程工具在游戏开发场景下缺乏具体垂直领域知识的问题，通过结构化的技能库让通用大模型掌握游戏设计细节。安装工具要求 Python 3.10 及以上环境，运行 npx skills add 命令即可将技能包注入到 Agent 的配置目录中。

**「实用价值」** 该工具为独立开发者和游戏原型团队提供了即插即用的工作流，尤其能显著降低在 AI 辅助下实现复杂战斗机制（如连招判定、命中停顿、终结技演出）的沟通成本，使开发者能用自然语言直接获取符合游戏设计规范的代码逻辑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jammyfu/open-game-skills">GitHub - jammyfu/open-game-skills: Build games with coding ...</a></li>
<li><a href="https://github.com/jammyfu/open-game-skills/tree/main/">GitHub - jammyfu/open-game-skills: Open-source agent skill ...</a></li>
<li><a href="https://www.skills.sh/jammyfu/open-game-skills">jammyfu/open-game-skills — Agent skills</a></li>

</ul>
</details>

**标签**: `#AI游戏开发`, `#开源项目`, `#AI编程工作流`, `#游戏引擎`, `#实用工具`

---

<a id="item-ai-product-3"></a>
### [Muse 第三方连接器 Skills 库上线](https://github.com/anil-matcha/awesome-muse-connectors) ⭐️ 8.0/10

开发者 Anil Matcha 开源了 GitHub 仓库 awesome-muse-connectors，为 Muse 用户提供了 150 个现成的第三方连接器 Skills 库以及自动化工作流模板。这些资源覆盖了竞品动态追踪、行业研究报告生成、邮件自动筛选、订阅服务与重复支出检查、旅行规划以及原始素材转化为创作内容等多个场景，并且明确标注了每个连接器所需的权限及授权方法。该仓库已完全开源，目前可供用户直接获取和使用。

telegram · openclaw1024 · 12月27日 08:05

**「背景痛点」** 此前 Muse 用户在接入各类第三方服务、搭建复杂的自动化 AI 代理流程时，面临需要反复查阅文档、配置参数和编写脚本的较高门槛。该资源库通过提供结构化的 Skills 和即用型模板，将分散的配置过程整合为可直接复用的标准化方案。

**「实用建议」** 对于有实际生产力提升需求的创作者和开发者，该仓库可直接替代从零搭建 AI 代理流程的过程，大幅缩短从构思到落地的工作流搭建周期。在使用前，建议仔细核对仓库中列出的每个连接器的权限要求与授权方式，以确保数据安全。

**标签**: `#Muse`, `#GitHub 开源资源`, `#AI 工作流`, `#自动化脚本`, `#效率工具`

---

<a id="item-ai-product-4"></a>
### [用 6 个 MCP 插件搭出 AI 家庭教师](https://github.com/openags/paper-search-mcp) ⭐️ 8.0/10

教程展示了如何将 6 个 MCP 插件挂载到 AI 助手 Muse 上，构建覆盖论文检索、视频总结、PDF 解析、文献管理、图表绘制与记忆卡片生成的完整学习工作流。该方案主要面向有自主学习需求的学生及职场人士，通过集成 Paper Search、YouTube Transcript、Docling、Zotero、Draw.io 和 Anki 等工具，将原本分散的学习环节整合为闭环。所有工具均已上线，其中 5 个为免费开源项目，可直接从 GitHub 获取；Draw.io 本身为免费网页应用，其 MCP 接口也免费开放。用户可将教程直接发给 Muse，由其自动完成兼容性检查、安装与初始配置。

telegram · openclaw1024 · 12月27日 17:07

**「背景说明」** 传统 AI 助手仅能给出单一答案，难以承接多步骤、跨工具的学习流程。该教程解决的核心痛点是学习资源分散——论文在 arXiv、视频在 YouTube、文献在 Zotero、复习在 Anki——以及各工具之间缺乏统一入口。通过将 6 个 MCP 服务接入 Muse，用户可在单一对话界面完成从资料获取到知识固化的全过程，无需在多个平台间切换。

**「实用建议」** 最可落地的操作是将整篇教程原文直接发送给 Muse，让 AI 自行完成插件安装与初始配置，而非手动逐项设置。需要留意的是，Zotero MCP 依赖本地 Zotero 数据库，Anki MCP 需连接 Anki 应用，Docling 对扫描件 OCR 效果取决于图像质量——这三项并非纯云端调用，首次使用前需确认本地环境已就绪。

**标签**: `#AI学习工作流`, `#MCP应用`, `#效率工具`, `#Agent实操`, `#知识库构建`

---

<a id="item-ai-product-5"></a>
### [开源工具 Mimvox 实现本地 AI 语音克隆与多语言配音](https://github.com/tarpetos/mimvox) ⭐️ 8.0/10

Mimvox 是一款完全在本地运行的开源 AI 语音克隆与多语言配音工具，允许用户通过导入录音或跟读引导文本创建个人声音模型。该工具支持 70 种语言的朗读，并具备视频翻译配音和电子书转有声书（支持 PDF、EPUB 等格式）功能，同时保留原片背景音乐和音效。Mimvox 提供本地 API 和 MCP 服务，可让 AI 助手调用其语音功能。项目已发布在 GitHub，支持 Windows、Linux 和 Apple Silicon Mac，无需注册账号，且所有录音、模型和生成音频均保存在本机。

telegram · openclaw1024 · 12月27日 23:26

**「背景信息」** 与依赖云端 API 的传统 AI 配音工具不同，Mimvox 将语音生成工作流完全置于本地环境，旨在解决创作者对个人声音数据和隐私保护的顾虑。

**「实用价值」** 通过本地 API 和 MCP 服务的接入，用户可以直接将语音生成功能集成到 AI 助手中，为开发者提供了一条无需外传数据即可实现个性化语音交互的新路径，特别适用于对隐私有严格要求的场景。

**标签**: `#AI 语音克隆`, `#MCP`, `#本地 AI`, `#视频配音`, `#开源项目`

---

## 国内公司与产业动态

<a id="item-cn-industry-1"></a>
### [美团推出独立 AI 助手“小美”构建自有入口](https://www.tmtpost.com/8253864.html) ⭐️ 8.0/10

12 月 21 日，美团推出基于 Personal Agent 架构的独立 AI 助手“小美”App。该产品集成了持续记忆、情景感知、实时语音及定时任务等能力，能够连接外卖、闪购、到店、酒旅及打车等本地生活服务，并在用户授权后通过 AI 钱包完成部分交易。

rss · 钛媒体 · 12月27日 10:52

**「背景脉络」** 早在 2025 年 9 月，美团已开启小美公测，当时主要定位围绕 AI 点外卖场景。经过一年多的试水与迭代，小美完成了从单次指令响应到个人智能体的产品重构，最终以独立 App 形态进入市场，以应对流量分发机制变化及竞争压力。

**「行业影响」** 美团通过“小团”（主 App 内提效）、“小美”（独立 Agent 入口）及外部 AI 合作形成三层 AI 入口体系，旨在防止在 AI 流量重构中退化为底层履约接口。这一布局利用其积累的商户与履约数据，将服务网络优势延伸至个人智能体领域，与京东、阿里等友商的 AI 竞争逻辑形成差异。

**标签**: `#美团AI`, `#小美助手`, `#Personal Agent`, `#本地生活`, `#战略分析`

---

<a id="item-cn-industry-2"></a>
### [MiniMax 宣布语音浏览器操控插件即将上线](https://x.com/Ronny_MiniMax/status/2136849610161508575) ⭐️ 8.0/10

MiniMax Code 研发负责人何涛于 12 月 27 日确认，实时浏览器操控功能将很快登陆 MiniMax 浏览器插件。官方演示录屏显示，该插件可响应语音指令，在飞书画板分别以 8.3 秒和 10.3 秒完成绘图，并能在 19.83 秒内于问卷平台建立并填写完整表单。官方明确该方案基于语音转文本和停顿切分指令的折中技术实现，并非采用原生实时语音模型。

telegram · onemillion\_ai · 12月27日 05:13

**「与 OpenAI 的竞品对比」** 此次技术储备直接对标 OpenAI 于 12 月 14 日推出的实时桌面操控功能 Skydive。与 OpenAI 依靠模型与底层基础设施整体优化驱动的架构不同，MiniMax 团队现阶段选择利用现有模型将浏览器操控体验做顺，以快速实现功能落地。

**「行业技术路线选择」** MiniMax 的折中方案在保障 AI 编程工具快速迭代的同时，向开发者展示了不依赖底层架构大改即可实现实时交互的务实技术路径。官方表示，整机桌面操控版本也在研发中，未来将填补与 OpenAI 在整体系统控制上的差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows">Using Skydive on Mac and Windows - OpenAI Help Center</a></li>
<li><a href="https://learn.chatgpt.com/docs/features/skydive">Skydive | ChatGPT Learn</a></li>

</ul>
</details>

**标签**: `#MiniMax`, `#AI编程工具`, `#浏览器自动化`, `#竞品跟进`, `#何涛`

---

<a id="item-cn-industry-3"></a>
### [智元机器人 12 月 29 日发布具身偶像 NORA](https://www.bilibili.com/video/BV1jr2jzGE1B/) ⭐️ 8.0/10

智元机器人官方预告将于 12 月 29 日全球首发超拟人高阶智能机器人 NORA，并宣布将其定位为全球首个“具身偶像”。发布会定于当日 14:30 在智元 AGIBOT 视频号、B 站及小红书平台同步直播。此次发布标志着该公司的产品重心开始向消费级与娱乐场景延伸。

telegram · zaihuapd · 12月27日 12:18

**「背景脉络」** 作为国内具身智能领域的头部企业，智元机器人此前主要聚焦于工业制造场景的人形机器人研发与部署。此次推出面向偶像经济与人机交互的 NORA，是其在 B 端市场之外探索 C 端娱乐应用的战略动作，也是“具身智能偶像”这一新商业概念的实际落地尝试。

**「行业影响」** 将人形机器人从生产工具拓展至情感陪伴与娱乐表演赛道，有望为具身智能开辟全新的消费级商业化路径，并倒逼竞品企业在硬件拟人度与人机情感交互能力上加速迭代。

**标签**: `#具身智能`, `#智元机器人`, `#人形机器人`, `#稚晖君`, `#硬件发布`

---

## 商业洞察与全球视野

<a id="item-biz-insight-1"></a>
### [OpenAI 宣称 AI 证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 10.0/10

OpenAI 宣布其内部 AI 系统已证明伯奇与斯温纳顿-戴尔猜想（BSD 猜想）的一个更强形式，该猜想是七大数学千禧年大奖难题之一。这一结果于 12 月 27 日公布，距离 12 月 19 日提出较弱形式的证明仅隔 6 天，证明文件已上传至 GitHub。需要强调的是，该模型在证明过程中还提出了两个新的数学理论，其中一个独立涉及 4 篇配套长文。伦敦数学教授 Abhishek Saha 认为这些新理论的出现显示出类似递归自我改进的迹象。目前，这两份证明都仍处于待独立审查和验证的状态，尚未成为数学界公认的成果。

telegram · zaihuapd · 12月27日 13:53

**「行业背景」** BSD 猜想与黎曼假设、纳维-斯托克斯方程等并列为克雷数学研究所设立的七大千禧年大奖难题之一，解决任意一项可获得 100 万美元奖励，是衡量人类数学推理能力边界的标志性目标。此前，AI 系统在数学证明上的进展主要集中在已有已知结果的验证或简单定理的自动生成，而 OpenAI 此次从较弱形式在 6 天内推进到更强形式，并伴随新数学理论的提出，代表了大语言模型在抽象数学推理上的一次实质性跨越。

**「对国内 AI 的启示」** OpenAI 的这一进展表明，前沿大模型在复杂逻辑推理和形式化证明领域的能力正进入新阶段，国内 AI 研发团队需密切关注数学推理基准测试与验证流程的建立。递归自我改进的迹象意味着 AI 系统可能开始产生超出初始训练范围的新知识，这对评估 AGI 能力边界和构建安全的模型迭代机制提出了新的紧迫性。

**标签**: `#OpenAI`, `#AGI进展`, `#数学推理`, `#前沿技术`, `#全球AI大事`

---

<a id="item-biz-insight-2"></a>
### [AI 视频竞争：对手即客户的商业逻辑](https://www.huxiu.com/article/4917508.html?f=rss) ⭐️ 8.0/10

文章指出，AI 视频生成企业（如可灵、Runway）正通过 API 渠道将主要竞争对手转化为企业客户，形成“向敌人出售”的独特商业模式。可灵 2026 年一季度约 60%的收入来自 API（去年此比例为 30%），且其中超过 80%由少数“超级大客户”贡献，前五个月 API 收入前十中八家为海外公司，其中包括同类 AI 视频应用厂商。作者认为，竞争者通过借用对手的客户渠道和技术能力来扩大自身营收，但其中隐含的依赖风险和议价能力不对称是主要局限。

rss · 虎嗅 · 12月28日 00:52

**「背景信息」** 在 AI 视频生成赛道中，模型提供商过去主要依赖自有 App 的会员和积分订阅盈利，而企业客户（广告公司、内容制作方等）对视频生成工具的需求正快速上升。与此同时，一些平台型公司（如 Runway）选择聚合多家模型（包括竞争对手的模型）以满足企业客户对多模型、多能力的偏好。

**「启示」** 对中国 AI 视频产品与创业者而言，该商业逻辑提示：API 渠道是扩展收入的关键杠杆，但也要求企业评估对少数大型客户和竞争对手的依赖度，避免在技术能力被客户选择权所制衡的情况下出现收入波动。同时，向客户工作流下游延伸（如内容制作、发行）需权衡资源投入与毛利空间，避免业务扩张稀释盈利。

**标签**: `#AI视频`, `#商业模式`, `#API经济`, `#可灵`, `#竞争策略`

---
{% endraw %}
