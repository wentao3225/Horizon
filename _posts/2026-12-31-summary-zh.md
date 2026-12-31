---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 140 条内容中筛选出 12 条重要资讯。

---

**AI 新产品与新玩法**
1. [OpenAI 推 iOS 功能：iPhone 直建 App，绕开 App Store](#item-ai-product-1) ⭐️ 8.0/10
2. [SenPai Academy：用 Markdown 框架教 AI 引导式带学](#item-ai-product-2) ⭐️ 8.0/10
3. [Research Agent Skills：250 项科研技能防 AI 幻觉引用](#item-ai-product-3) ⭐️ 8.0/10
4. [谷歌开源 Harness2：通过优化运行架构实现 Agent 自我进化](#item-ai-product-4) ⭐️ 8.0/10
5. [Cherry Studio 更新：支持多模型与本地 AI](#item-ai-product-5) ⭐️ 8.0/10
6. [AutoClip 开源 AI 剪辑：本地离线提取长视频高光片段](#item-ai-product-6) ⭐️ 8.0/10

**国内公司与产业动态**
1. [L2 辅助驾驶强制性国标 2027 年实施](#item-cn-industry-1) ⭐️ 9.0/10
2. [Seedance 年收入近 45 亿，3.0 押注大参数](#item-cn-industry-2) ⭐️ 9.0/10
3. [华为预计 2026 年营收破万亿，2027 年聚焦算力基建](#item-cn-industry-3) ⭐️ 9.0/10
4. [大众将合肥研发整车平台与架构推向海外](#item-cn-industry-4) ⭐️ 8.0/10

**商业洞察与全球视野**
1. [Storybook 11 发布：AI 智能体成为 UI 工具核心用户](#item-biz-insight-1) ⭐️ 8.0/10
2. [摩尔线程发国产 GPU S6000 冲刺十万卡集群](#item-biz-insight-2) ⭐️ 8.0/10

---

## AI 新产品与新玩法

<a id="item-ai-product-1"></a>
### [OpenAI 推 iOS 功能：iPhone 直建 App，绕开 App Store](https://mp.weixin.qq.com/s?__biz=MTMwNDMwODQ0MQ==&amp;mid=2653120086&amp;idx=1&amp;sn=42bfd06dda831303b0f070d4bd739ab7) ⭐️ 8.0/10

OpenAI 已于 12 月 29 日推出 iOS 新功能，允许用户直接在 iPhone 上构建并预览 App，无需通过 App Store 上架。该功能降低了应用开发门槛，但主要处于功能发布初期，具体生成能力限制、是否支持发布分发以及是否收费等信息未在提供的材料中明确。此功能目前主要面向能体验该特性的 iPhone 用户。

rss · 极客公园 · 12月30日 12:58

**「功能背景」** 此前，安卓系统通过 Google 的 AI Studio 已实现了一句话生成并安装 App 的闭环，但 iOS 因 App Store 严格的审核指南（如 2.5.2 条）一直封闭，用户无法绕过商店分发。

**标签**: `#OpenAI`, `#iOS开发`, `#AI应用`, `#App Store`, `#生成式AI`

---

<a id="item-ai-product-2"></a>
### [SenPai Academy：用 Markdown 框架教 AI 引导式带学](https://github.com/MatinSenPai/senpai-academy) ⭐️ 8.0/10

SenPai Academy 是一款免费、基于 Markdown 的开源 AI 引导式教学框架，专为希望在自学中真正掌握知识而非仅仅获取答案的用户设计。该框架可通过提示词约束 AI 充当苏格拉底式导师，按“先出小例子、再让学习者动手、卡住时仅给单点提示并等待作答后点评”的节奏推进，仓库内已整理 274 个涵盖编程、外语、物理、备考等方向的教学场景。目前项目已上线于 GitHub，兼容 Claude Code、Codex、Gemini CLI 等主流 Agent，且无需账号注册或安装 Python，用户甚至只需将 CHAT.md 文件内容贴入普通聊天窗口即可使用。

telegram · openclaw1024 · 12月30日 05:11

**「背景」** 在以往的 AI 辅助自学场景中，主流痛点是 AI 智能体往往直接吐出标准答案，导致学习者虽然看似听懂但实际动手能力未得到内化。SenPai Academy 正是为了改变这种“被动接收”的交互习惯，利用 Markdown 文件和提示词工程来规范 AI 的教学边界，从而建立起一套主动引导的学习工作流。

**「使用建议」** 对于想要系统提升某一技能的用户，可以直接克隆该项目并使用其对应的 Markdown 文件作为系统提示词，替代传统的直接提问；同时，建议开启学习进度追踪功能，将作答记录生成相互链接的 Obsidian 笔记以便长期复习，该设计也允许用户在不同 AI Agent 之间无缝切换并延续学习进度。

**标签**: `#AI学习工作流`, `#提示词工程`, `#Obsidian笔记`, `#Agent应用`, `#自主学习方法`

---

<a id="item-ai-product-3"></a>
### [Research Agent Skills：250 项科研技能防 AI 幻觉引用](https://github.com/KalarisLabs/research-agent-skills) ⭐️ 8.0/10

Research Agent Skills 是一个开源项目，汇集 250 项面向学术研究的 Agent 技能，旨在解决 AI 辅助写论文时的幻觉引用和误用撤稿文献问题。它通过脚本直连 Crossref、DataCite、OpenAlex 和 arXiv 等数据库逐条核查引用，未查到 DOI 则直接标为“未验证”。该项目已上线 GitHub，遵循开放的 Agent Skills 规范，可一键安装到 Claude Code、Codex、Cursor、Gemini CLI 等主流工具，覆盖生物信息、化学、临床医学等 21 个研究方向，并适配 Nature、Science、IEEE、NeurIPS 等期刊会议的排版格式。

telegram · openclaw1024 · 12月30日 11:26

**「背景」** 在使用大模型辅助撰写论文或文献综述时，一个普遍痛点是模型会一本正经地编造不存在的参考文献，甚至将已撤稿的文章混入正文，且仅依赖模型记忆的核查方式可靠性不足。

**「实用价值」** 对于科研工作者而言，用脚本查库核引替代纯模型记忆是显著的可靠性提升。在项目的 21 条标注测试中，该方法成功揪出 4 条篡改、4 条编造和 2 条撤稿文献；在 23 项科研评测中，带此技能组赢下 21 项，均分从 4.3 提升至 7.4。

**标签**: `#科研工具`, `#Agent Skills`, `#引用核查`, `#学术写作`, `#开源项目`

---

<a id="item-ai-product-4"></a>
### [谷歌开源 Harness2：通过优化运行架构实现 Agent 自我进化](https://github.com/google-research/harness2) ⭐️ 8.0/10

谷歌研究团队已开源 Harness2 框架，当前 GitHub 星数达 34 万，采用 Apache 2.0 协议。该框架在完全不修改底层模型参数的前提下，通过递归优化 Agent 的八个运行架构组件（系统提示词、安全规则、记忆系统、工具调用策略、子智能体、Skills、Scripts 和 Plugins），实现智能体的自我进化。官方测试显示其在 WorkBuddy-Bench 最高提升 11.5 分，LAB 部分通过率最高提升 11.8 个百分点。需要明确的是，该框架目前定位为研究型框架，而非开箱即用的个人助手，且官方实验数据在迁移至其他任务时未必能复现同等效果。

telegram · openclaw1024 · 12月30日 14:17

**「设计背景」** 传统 Agent 在执行任务失败后，通常只能选择从头重新开始，缺乏基于执行结果进行自我修正的机制。Harness2 针对这一痛点，设计了双层递归优化机制：内层负责提升当前任务的执行质量，外层则将成功或失败的经验沉淀下来，持续优化架构以改善后续任务的执行表现。

**「对开发者的启示」** Agent 开发者可以接入 Codex、OpenCode 等现有工具链，尝试在不重训模型的情况下，通过 Harness2 优化 Agent 的提示词、记忆与工具调用策略等架构层配置。这种思路提示未来的 Agent 能力评估将不再仅仅依赖底层模型，其是否具备一套能持续自我优化的运行架构（Harness）同样成为决定智能体上限的关键因素。

**标签**: `#AI Agent`, `#开源项目`, `#谷歌`, `#自我进化`, `#Agent 架构`

---

<a id="item-ai-product-5"></a>
### [Cherry Studio 更新：支持多模型与本地 AI](https://github.com/CherryHQ/cherry-studio) ⭐️ 8.0/10

Cherry Studio 是一款支持 Windows、macOS 和 Linux 的开源跨平台 AI 工作台，目前 iOS 和 Android 手机版也已上线。它为开发者和创作者提供了一站式解决方案，支持多模型接入（包括通过 Ollama 和 LM Studio 使用本地模型）、智能体工作流、知识库管理以及图像生成。用户可以整合聊天、文档处理和自动化任务，显著降低了多工具协同的门槛。

telegram · openclaw1024 · 12月30日 14:27

**「痛点解决」** 此前，许多用户需要分别使用不同的工具来管理多个 AI 模型、处理文件和运行自动化流程。Cherry Studio 解决了这一痛点，将聊天窗口、模型配置、知识库及 MCP 扩展等功能整合在单一应用内，让复杂的 AI 工作流更加易于管理。

**「核心优势」** 对于依赖 AI 进行内容创作或开发的用户而言，Cherry Studio 的“模型对答”功能（允许比较多个模型对同一问题的回答）和可自定义权限的智能体，能直接提升多模态任务的效率。此外，其定时任务和频道接入功能也使其成为一个强大的自动化辅助工具。

**标签**: `#Cherry Studio`, `#开源 AI 工作台`, `#多模型管理`, `#智能体`, `#本地模型`

---

<a id="item-ai-product-6"></a>
### [AutoClip 开源 AI 剪辑：本地离线提取长视频高光片段](https://github.com/zhouxiaoka/autoclip) ⭐️ 8.0/10

AutoClip 是一款已上线的本地优先开源 AI 视频剪辑工具，专为创作者和开发者提供离线长视频转短内容的工作流。用户可输入视频链接或本地文件，工具会自动识别高光片段，跟踪人物，并生成包含字幕、封面及发布文案的短视频，适配抖音、小红书、B 站及 TikTok 等平台。该工具完全支持在本地电脑进行剪辑与渲染，可通过配置本地模型实现无联网运行，且已集成 MCP 接口供智能体调用。

telegram · openclaw1024 · 12月30日 18:27

**「产品背景」** AutoClip 的产品定位对标 OpusClip，旨在解决播客、访谈和直播等长视频素材中提取可用片段耗时长且需反复上传云端的问题。该工具通过支持 Ollama 或 LM Studio 配合 Whisper、SenseVoice 等模型，提供了一套无需上传数据、不依赖排队机制的替代方案。

**「实用影响」** 创作者可利用其本地处理机制大幅提升内容分发效率，实现从直播回放直接生成多平台短视频，并保留字幕微调与定时发布能力。需要注意的是，完全离线运行需要用户自备相应的模型环境，对本地硬件计算资源有一定要求。

**标签**: `#AI视频剪辑`, `#开源工具`, `#本地部署`, `#短视频自动化`, `#GitHub项目`

---

## 国内公司与产业动态

<a id="item-cn-industry-1"></a>
### [L2 辅助驾驶强制性国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 9.0/10

市场监管总局于 2026 年 12 月 30 日正式公布，我国首个 L2 级组合驾驶辅助强制性国家标准《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）将于 2027 年 1 月 1 日起施行。该标准将系统功能划分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测、人机交互设计及责任边界作出明确规定。试验场景覆盖了施工区域识别与响应、环岛通行等国内典型道路状况，同时规定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「发布脉络」** 该强制性国家标准并非突然出台，而是经历了完整的制定与公示流程。GB 47955—2026 标准于 2026 年 7 月 2 日经国家标准公告正式发布，随后在工信部等渠道通过“一图读懂”等形式进行了官方解读，明确了其适用于领航组合驾驶辅助、基础单车道及基础多车道三类系统的安全要求与检验方法。

**「行业影响」** 作为首个针对 L2 级辅助驾驶的强制性国标，该标准确立了国内智能驾驶功能的合规底线，车企在 2027 年 1 月后量产新车时，其组合驾驶辅助系统必须通过相应的型式判定与试验。这将直接倒逼产业链上游的传感器、算法供应商及测试验证机构对标新标准，加速行业从“功能竞赛”向“安全合规竞赛”转变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miit.gov.cn/zwgk/zcjd/art/2026/art_43dcb370f6a4459cb6dea8cfe5564abf.html">一图读懂强制性国家 标 准 GB 47955 — 2026 ...</a></li>
<li><a href="https://www.hnbzw.com/Standard/StdDetail.aspx?ekdHR4nH7qpOntcQPOPON+mEQafHG7/J">【 标 准 信息】 GB 47955 - 2026 -湖南省 标 准 信息公共服务平台</a></li>

</ul>
</details>

**标签**: `#强制性国标`, `#L2辅助驾驶`, `#市场监管总局`, `#智能网联汽车`, `#行业合规`

---

<a id="item-cn-industry-2"></a>
### [Seedance 年收入近 45 亿，3.0 押注大参数](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 9.0/10

《晚点 LatePost》独家报道，字节跳动视频生成模型 Seedance 在 2026 年下半年的年化经常性收入（ARR）曾一度接近 45 亿美元，约为当年 6 月的两倍多，但目前已回落，且该业务占火山引擎 AI 服务销售额的一半以上。火山引擎相关负责人回应称上述 ARR 数据不实，并指出 12 月 16 日刚公布的字节全大模型业务 ARR 已突破 500 亿元，单款 Seedance 占比超六成有悖逻辑。据报道，字节计划在 2027 年春节前后推出 Seedance 3.0，该版本将采用大参数设计，语言与视觉共用主干，并强化 Agent 能力。

telegram · onemillion\_ai · 12月30日 08:01

**「行业背景」** 在阿里新模型 HappyWan 推出后，其部分场景性能被评估已超越 Seedance 2.5，且 HappyWan 的公开报价仅为 Seedance 2.5 的三分之一，引发了市场对其价格战压力的担忧。此前行业已有 Seedance 2.5 提供原生音频和导演级控制功能的商业化版本。

**「影响」** 随着 Seedance 3.0 引入语言和推理训练，且美国监管可能减少中国公司海外算力调用，字节内部高性能算力在视频模型与下一代语言模型间的争夺将更加激烈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wavespeed.ai/models/bytedance/seedance-2.5/text-to-video">Seedance 2.5 Text-to- Video API | WaveSpeed</a></li>

</ul>
</details>

**标签**: `#字节跳动`, `#Seedance`, `#AI视频生成`, `#商业变现`, `#火山引擎`

---

<a id="item-cn-industry-3"></a>
### [华为预计 2026 年营收破万亿，2027 年聚焦算力基建](https://www.huawei.com/cn/special-release/new-year-message-2027) ⭐️ 9.0/10

华为轮值董事长徐直军于 2026 年 12 月 30 日发布新年致辞，官方预计公司 2026 年销售收入将超过 1 万亿元人民币，创下历史新高。华为宣布 2027 年将集中有限资源用于算力基础设施建设，升腾 950 系列产品已规模服务互联网和模型企业。同时，盘古大模型战略调整为开源配套模式，基础软件依靠开源扩大生态，而核心商业路径明确回归硬件与服务销售。

telegram · onemillion\_ai · 12月30日 11:04

**「背景信息」** 此前在 2026 年 11 月，华为云已下线两款开源盘古 2.0 模型的云端托管服务，并直接建议客户改用 DeepSeek 和智谱的模型。此次调整标志着华为盘古大模型从独立产品转向辅助自家硬件、网络设备及算力平台的定位，旨在通过开源适配拉动升腾的开发者与产业生态。

**「行业影响」** 随着全球 AI 关键资源争夺加剧及半导体供应持续紧张，华为对内部提出严控“虚胖”及拒绝傲慢的要求。这一战略收缩与聚焦将加速国内算力供应链的独立化进程，迫使上下游合作伙伴适应华为以硬件和服务为核心的新商业边界。

**标签**: `#华为`, `#算力基建`, `#升腾950`, `#盘古大模型`, `#营收新高`

---

<a id="item-cn-industry-4"></a>
### [大众将合肥研发整车平台与架构推向海外](https://www.huxiu.com/article/4918639.html?f=rss) ⭐️ 8.0/10

大众汽车宣布，其位于合肥的研发中心与中国伙伴联合开发的紧凑型主平台（CMP）及中国电子电气架构（CEA），将装进面向南美等“全球南方”市场的下一代车型，并计划在本十年末前在南美率先落地。大众同时宣布未来几年将更多中国生产的整车出口至南美和非洲，并推出一套包含 850 伏快充与 L3 级自动驾驶预留能力的 VEGA 技术包。这些技术主要服务于新兴市场，暂未计划进入欧洲和北美市场。

rss · 虎嗅 · 12月31日 00:18

**「研发重心转移背景」** 由于大众在华销量大幅下滑及全球裁员压力，其正试图将中国业务改造为高成本的研发和出口基地。此次行动依托于 2024 年成立的合肥中国技术公司（VCTC），该中心被赋予独立开发新平台的权限，以缩短审批链并提升开发效率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/volkswagen-strategy-shift-plans-globalise-china-developed-technology-2026-10-28/">Volkswagen, in strategy shift, plans to globalise China ...</a></li>
<li><a href="https://www.businessday.co.za/world/international-companies/2026-10-28-volkswagen-strategy-shift-banks-on-china-for-global-push/">Volkswagen strategy shift banks on China for global push</a></li>

</ul>
</details>

**标签**: `#大众汽车`, `#研发出海`, `#合肥`, `#电子电气架构`, `#全球化战略`

---

## 商业洞察与全球视野

<a id="item-biz-insight-1"></a>
### [Storybook 11 发布：AI 智能体成为 UI 工具核心用户](https://www.infoq.cn/article/Sa38hhtJwuwAYudziL4m) ⭐️ 8.0/10

Chromatic 发布 Storybook 11，确立其作为“人类与 AI 智能体共享 UI 工作台”的新定位，重点将 AI 编码智能体纳入一等公民用户。为此，官方新增了四个智能体工作流技能（如 \`component-docs\` 和 \`test-stories\`）及一个无界面 CLI，并推出了稳定的 CSF 4 工厂 API 以提升类型安全性。官方基准测试显示，结合这些新功能，任务完成速度最高可提升 41%，token 消耗最多减少 31%，代码精简 16%，且组件复用错误数量约减少一半。需注意，这些性能数据仅为 Chromatic 团队内部测试结果，不同项目环境下的实际收益可能存在差异。

rss · InfoQ中文 · 12月31日 03:00

**「CSF 4 演进与生态支持」** Storybook 11 将此前处于预览阶段的 CSF 4 正式推向稳定，通过工厂函数模式替代 CSF 3 的类型断言，在保留旧版故事文件兼容性的同时，允许开发者按需增量迁移，降低升级门槛。与此同时，官方对 React、Vue、Angular、Svelte 和 Web Components 框架的文档生成能力进行了全面更新，并明确面向 Claude Code 和 Codex 等主流编码智能体提供官方插件支持，以适配多智能体并行开发的现代工作流。

**「对中国开发者的启示」** 此次发布表明，主流前端基础设施正在从“人类阅读文档”向“人机协同操作”转变。对于采用 Storybook 构建设计系统的团队，关注新 CLI 技能能否被内部 AI 编码智能体调用，以及将 CSF 3 故事逐步迁移至 CSF 4，将有助于在利用 AI 提升开发效率的同时，确保组件用例具备更强的类型约束和文档一致性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/12/storybook-11-agent-skills/">Storybook Releases Version 11 with Agent Skills, CSF 4 ...</a></li>
<li><a href="https://storybook.js.org/blog/storybook-11/">Storybook 11</a></li>
<li><a href="https://storybook.js.org/docs/11/releases/migration-guide">Migration guide for Storybook 11 | Storybook docs</a></li>

</ul>
</details>

**标签**: `#Storybook 11`, `#UI 组件工具`, `#AI 智能体`, `#基准测试`, `#开发者生态`

---

<a id="item-biz-insight-2"></a>
### [摩尔线程发国产 GPU S6000 冲刺十万卡集群](https://www.infoq.cn/article/RaY62YGCUvPPq8Pa9aUC) ⭐️ 8.0/10

在 2026 年 12 月 29 日的 MUSA 开发者大会上，摩尔线程发布了新一代旗舰 GPU MTT S6000 及配套全国产化晶圆，展示了名为“庐山”工程的供应链成果。该芯片的 AI 算力达到上一代 S5000 的 3 倍，并支撑起从单机 16 卡到十万卡级（KUAE 3.0）智算集群的完整方案。摩尔线程方面公布的测试数据称，S6000 运行特定版本模型时单用户输出速度可达 480 Token/s，京东已宣布计划与其共建十万卡集群，且超 1.2 万张旧卡已开始用于万亿参数级科学模型的训练。

rss · InfoQ中文 · 12月30日 12:30

**「行业竞争背景」** 在国内大模型向十万亿参数规模演进，以及先进制程受限的背景下，摩尔线程试图通过全国产化算力全链条和十万卡集群方案，为本土前沿模型研发提供算力底座。

**「算力生态与成本考量」** 摩尔线程通过引入 AI 智能体自动完成算子优化与软件迁移，以及构建新旧 GPU 分工的推理架构，试图降低大模型训练与部署的门槛和总成本，这一“以时间换空间”的策略对国内 AI 从业者评估算力供应商的实际落地能力具有参考价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261230A09V9D00">摩尔线程MDC 2026连发智算新品：全链条国产化，带来MTT S6000/S180等</a></li>
<li><a href="https://www.expreview.com/120093.html">摩尔线程MDC 2026连发智算新品：全链条国产化，带来MTT S6000/S180等</a></li>
<li><a href="https://www.thepaper.cn/newsDetail_forward_34806615">摩尔线程发布旗舰级GPU S6000，全国产化“庐山”工程亮相_10%公司_澎湃...</a></li>

</ul>
</details>

**标签**: `#摩尔线程`, `#国产GPU`, `#AI算力`, `#智算集群`, `#芯片供应链`

---
{% endraw %}
