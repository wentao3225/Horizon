---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 69 条内容中筛选出 11 条重要资讯。

---

**AI 新产品与新玩法**
1. [Rust 开源项目复刻微信原生协议](#item-ai-product-1) ⭐️ 9.0/10
2. [CapCut 自动字幕与 AI 剪辑全流程教学](#item-ai-product-2) ⭐️ 8.0/10
3. [GitHub 开源仓库提供 300 个 Muse 生活场景提示词](#item-ai-product-3) ⭐️ 8.0/10
4. [Dataify 上线 AI Web API 助 Agent 实时获取网页数据](#item-ai-product-4) ⭐️ 7.0/10
5. [Hyperhands 发布 F1 仿生灵巧手](#item-ai-product-5) ⭐️ 7.0/10

**国内公司与产业动态**
1. [蚂蚁百灵开源 Ling-3.3-flash：分数超 DeepSeek](#item-cn-industry-1) ⭐️ 9.0/10
2. [蚂蚁百灵开源 Ling-3.3-flash](#item-cn-industry-2) ⭐️ 8.0/10
3. [国家数据局拟加速制定 AI 数据使用规则](#item-cn-industry-3) ⭐️ 8.0/10
4. [软银暂缓 SB Energy 上市以缓解 AI 基建资金压力](#item-cn-industry-4) ⭐️ 7.0/10

**商业洞察与全球视野**
1. [蚂蚁百灵 Ling-3.3-flash 发布：复杂任务执行与 Token 效率双提升](#item-biz-insight-1) ⭐️ 7.0/10
2. [诺和诺德 337 调查直击中国多肽供应链](#item-biz-insight-2) ⭐️ 7.0/10

---

## AI 新产品与新玩法

<a id="item-ai-product-1"></a>
### [Rust 开源项目复刻微信原生协议](https://github.com/thisnick/agent-wechat) ⭐️ 9.0/10

agent-wechat 是一个用纯 Rust 编写的开源独立微信客户端，旨在让用户无需运行官方应用即可使用微信功能。该项目从零复刻了微信原生协议栈，支持 1:1/群组音视频通话、朋友圈、小程序、转账红包等全功能。它采用统一架构提供跨平台桌面端、CLI、HTTP/SSE/WebSocket API 及 AI Agent 插件，代码无 OpenSSL 依赖且可编译为 WASM。

telegram · zaihuapd · 12月26日 14:33

**「项目背景」** 该开源项目基于官方微信 Linux 版实现，旨在将完整的微信客户端功能带至桌面、CLI、API 和 AI agent 环境。它能直接存储和读取官方微信 Linux 数据格式，支持导入现有微信配置文件并保留历史消息。项目于 2026 年 12 月 17 日在 GitHub 上线，近期版本 4.16.0 优化了官方公众号消息的数据路由逻辑，使其与官方 Linux 客户端保持一致。

**「实际影响」** 该项目彻底绕过了传统 DLL Hook 和 RPA 技术带来的封号风险与维护局限，显著降低了开发者构建 AI 微信自动化代理的门槛。对于需要统一 API 和 AI Agent 插件接口的开发者而言，这种全形态支持使其成为构建智能机器人和 AI 应用落地的新基础设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent-wechat | agent-wechat - thisnick.github.io</a></li>
<li><a href="https://github.com/thisnick/agent-wechat/releases">Releases · thisnick/agent-wechat · GitHub</a></li>

</ul>
</details>

**标签**: `#开源项目`, `#AI Agent`, `#微信生态`, `#Rust`, `#自动化`

---

<a id="item-ai-product-2"></a>
### [CapCut 自动字幕与 AI 剪辑全流程教学](https://www.theai.tw/guide/capcut-tutorial) ⭐️ 8.0/10

CapCut 提供自动字幕、文字转语音等 AI 工具，支持手机、电脑和网页端剪辑。自动字幕生成后可翻译并套用样式，文字转语音支持 40 多种语言。该平台内建的影像模型包括 GPT Image 2、Nano Banana Pro 和 Seedream 系列等，功能现已可用，适合 Reels、TikTok、YouTube Shorts 创作者及旅游 Vlog 制作者。

telegram · aigongjuqbj · 12月26日 06:00

**「适用场景与商用限制」** 该教程面向希望利用 AI 工具快速制作短影音的用户，覆盖从自动字幕到 AI 影片生成的完整流程。需要注意的是，CapCut 内建的音乐和部分素材在商业使用上存在限制，制作商用影片时建议改用自己有授权或明确标示可商用的音乐。

**标签**: `#AI Video`, `#CapCut Tutorial`, `#Content Creation`, `#Practical Tools`, `#Auto Subtitles`

---

<a id="item-ai-product-3"></a>
### [GitHub 开源仓库提供 300 个 Muse 生活场景提示词](https://github.com/jasonbitsmith/muse-skills) ⭐️ 8.0/10

这是一个面向中国日常生活的 Muse AI 代理提示词资源库，目前已在 GitHub 平台上线。该开源项目免费提供了 300 个实用场景的预设提示词，涵盖京东价格监控、12306 火车票候补跟踪、支付宝账单分类以及高德打车记录整理报销等功能。每个场景均附带可直接复制的提示词，并明确标注了哪些操作仍需手动完成。

telegram · openclaw1024 · 12月26日 13:32

**「背景信息」** 针对国内用户在本地化应用生态（如京东、12306、支付宝、高德等）中使用 AI 代理时面临的语言障碍和场景适配不足的问题，该仓库整理了专门的提示词指南。它通过降低使用门槛，帮助用户将通用的 AI 代理能力快速应用于具体的个人生活事务中。

**「使用建议」** 国内 Muse 用户可以直接收藏该仓库，利用现成的提示词模板来处理购物、出行和财务记录等重复性琐事。值得注意的是，由于部分平台限制，用户仍需关注仓库中标记的“手动操作”环节，避免对 AI 能力产生不切实际的期望。

**标签**: `#AI Agent`, `#Prompt Collection`, `#Daily Life Scenarios`, `#Open Source Tools`, `#Productivity`

---

<a id="item-ai-product-4"></a>
### [Dataify 上线 AI Web API 助 Agent 实时获取网页数据](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973477&amp;idx=1&amp;sn=c1c383bc162c44b13d354d201cc17646) ⭐️ 7.0/10

全链路 AI 数据服务品牌 Dataify 上线了名为 AI Web API 的工具集，旨在帮助 AI Agent 高效获取和处理实时网页信息。该工具提供 Search（搜索）、Extract（提取）和 Map（站点发现）三项核心能力，可将搜索、网页采集和正文解析整合为一次 API 调用，并将网页转换为 Agent 可直接使用的 Markdown 等格式。目前该 API 已开放免费测试入口供用户领取积分体验。

rss · 量子位 · 12月26日 03:30

**「行业背景」** 随着 AI Agent 开始代替人类执行搜索、分析等任务，对高质量、实时网页数据的需求从训练阶段延伸至推理与执行阶段。此前网页多面向人类设计，包含大量无关信息，直接喂给模型会浪费 Token 并干扰判断，因此需要专用的接口将互联网信息“翻译”成 AI 能高效处理的结构化数据，Dataify 此前已与华为云在云基础设施层面开展合作以支撑此类服务部署。

**「实际应用场景」** 对于正在构建 AI Agent 或 RAG 应用的开发者而言，Dataify 的 API 能显著简化工作流，例如在市场调研或竞品追踪中，Agent 可通过 Search API 在搜索的同时直接获取正文，或调用 Map API 梳理整个网站的产品线层级，从而减少对网页内容的重复解析与干扰。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apihiver.com/apis/dataify-ai-web-api/overview">Dataify AI Web API : Docs, Endpoints &amp; Pricing — APIHiver</a></li>
<li><a href="https://www.dataify.com/en">Dataify - Real-Time Data &amp; AI Training Data for Agents</a></li>

</ul>
</details>

**标签**: `#AI Agent`, `#开发工具`, `#Cloudflare`, `#API接口`, `#智能体应用`

---

<a id="item-ai-product-5"></a>
### [Hyperhands 发布 F1 仿生灵巧手](https://mp.weixin.qq.com/s?__biz=MTMwNDMwODQ0MQ==&amp;mid=2653119884&amp;idx=1&amp;sn=35cd34c453cafda092eb91bbdcc5af0d) ⭐️ 7.0/10

Hyperhands 在 2026 年 12 月 9 日 GITEX Global 2026 展会全球首发其 F1 仿生灵巧手，该手拥有 37 个自由度并采用“无销轴”的腱绳驱动关节。它模拟人手肌腱和韧带结构，允许指节产生微小的被动旋转，以更好地贴合不规则物体表面。这种设计让机械手在无需电机大幅增加力度的情况下，通过调整指腹姿态即可稳固抓握，解决了传统销轴关节易滑落的技术痛点。

rss · 极客公园 · 12月26日 04:43

**「市场背景」** 随着具身智能机器人对灵巧手的需求增长，行业普遍面临技术未完全跑通应用的挑战。Hyperhands 此次在迪拜完成海外首秀，并已在展会上收到商业订单，展示了其将生物力学结构转化为工程落地的创新路径。

**「行业影响」** F1 灵巧手的出现为机器人抓取不规则物体提供了新的硬件思路。对于具身智能开发者而言，这种基于生物力学微调姿态的设计，能在现有电机功率受限的情况下提升抓握的通用性和稳定性，是替代传统销轴关节的潜在方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.morningstar.com/news/pr-newswire/20261209cn15910/hyperhands-debuts-world-first-pin-free-tendon-driven-f1-dexterous-hand-at-gitex-global-2026-bringing-commercial-orders-and-global-ambitions-to-dubai">Hyperhands Debuts World-First Pin-Free Tendon-Driven F1 ...</a></li>

</ul>
</details>

**标签**: `#具身智能`, `#灵巧手`, `#Hyperhands`, `#仿生机器人`, `#硬件创新`

---

## 国内公司与产业动态

<a id="item-cn-industry-1"></a>
### [蚂蚁百灵开源 Ling-3.3-flash：分数超 DeepSeek](https://x.com/AntLingAGI/status/2136548667024883920) ⭐️ 9.0/10

蚂蚁百灵于 12 月 26 日正式开源 560B 参数的原生多模态模型 Ling-3.3-flash，其每 Token 激活参数为 25B。该模型在第三方 Artificial Analysis 综合评测中得分 41，较上一代提升 11 分，略超 DeepSeek V4.1 Flash 的 40 分，并原生支持 100 万 Token 上下文。官方同时开源了配套提速小模型 DSpark 和终端编程工具 Ling-Harness，约 567GB 的 FP8 权重已上线 Hugging Face 和魔搭社区。

telegram · onemillion\_ai · 12月26日 05:22

**「背景」** Ling-3.3-flash 是蚂蚁集团自主研发并开源的 Ling 系列最新迭代，基于 MoE 架构，其参数规模与 18 天前的上一代 Ling-3.2-flash 保持一致，主要旨在提升复杂智能体任务、多模态理解及推理效率。

**「影响」** Ling-3.3-flash 在 100 万 Token 上下文下单机并发承载力达上一代的 2.75 倍，且 32 张多图输入的响应时间从 25.11 秒缩短至 12.34 秒，这为长程编码和复杂多模态工作流提供了更具性价比的开源部署方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qbitai.com/2026/12/519715.html">蚂蚁百灵发布 Ling-3.3-flash：参数规模不变，智能水平登顶开源 Flash...</a></li>
<li><a href="https://developer.ant-ling.com/zh-CN/docs/models/ling/">Ling</a></li>

</ul>
</details>

**标签**: `#蚂蚁百灵`, `#大模型开源`, `#Ling-3.3-flash`, `#多模态AI`, `#终端工具`

---

<a id="item-cn-industry-2"></a>
### [蚂蚁百灵开源 Ling-3.3-flash](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 8.0/10

12 月 26 日，蚂蚁百灵发布并开源 Ling-3.3-flash 模型，支持 1M Token 上下文，官方定价为每百万 Token 输入 2.2 元、输出 8.8 元。据第三方机构 Artificial Analysis 的智能指数，该模型全球开源模型中排名第二，在开源 Flash 模型中位居第一。

telegram · zaihuapd · 12月26日 07:55

**「背景」** Ling-3.3-flash 模型在 Artificial Analysis 智能指数上的得分从上一代的 30 分上升至 41 分。

**「影响」** 该模型在全球开源模型中排名第二且定位在开源 Flash 模型榜首，将直接影响同级别的全球开源模型竞争格局，同时以 1M 上下文和官方公开的定价数据，为下游调用方评估成本与上下文能力提供了新的对标。

**标签**: `#蚂蚁百灵`, `#开源大模型`, `#AI商业化`, `#Ling-3.3-flash`, `#国内AI动态`

---

<a id="item-cn-industry-3"></a>
### [国家数据局拟加速制定 AI 数据使用规则](https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports) ⭐️ 8.0/10

据央视 12 月 26 日报道，中国国家数据局宣布将加快制定细则，支持将合法获取的数据用于 AI 的训练与推理。该官方计划旨在覆盖数据权属、收益分配及安全治理等领域，但尚未公布具体的实施时间表。

telegram · zaihuapd · 12月26日 11:05

**「背景信息」** 此政策动作发生在国家数据局成立后，体现了中国试图在规范 AI 数据使用的同时，为行业确立明确合规路径以支持国内 AI 发展。

**标签**: `#AI政策`, `#国家数据局`, `#数据治理`, `#合规`

---

<a id="item-cn-industry-4"></a>
### [软银暂缓 SB Energy 上市以缓解 AI 基建资金压力](https://www.tmtpost.com/8253999.html) ⭐️ 7.0/10

据彭博社 2026 年 12 月 25 日报道，软银集团暂缓旗下数据中心开发商 SB Energy 的上市计划，原定以 500 亿美元估值融资数十亿美元以支撑其在美国俄亥俄州投资高达 5000 亿美元的 AI 数据中心项目。随着上市推迟，英伟达承诺的 15 亿美元后续注资也相应延迟；当日软银股价收跌 1.73%，较年内高点下跌超过一半。孙正义表示当前 AI 融资环境类似 2000 年互联网泡沫破裂时期，软银集团通过抵押 Arm 和 OpenAI 股份分别筹集了 50 亿和 100 亿美元，且软银四分之三的持股资产集中于 Arm 和 OpenAI。

rss · 钛媒体 · 12月27日 01:17

**「背景信息」** 软银此前于 3 月宣布 SB Energy 将在俄亥俄州建设总 IT 负载达 8 吉瓦的 AI 数据中心园区，并已与 OpenAI 签订价值约 4300 亿美元的 20 年期租赁合同，英伟达亦承诺提供最高 1050 亿美元的信用担保。竞争对手 Anthropic 已于 11 月 19 日在纳斯达克上市且市值突破 2 万亿美元，孙正义曾公开表示未投资 Anthropic 是失误。

**「行业影响」** 该事件凸显了 AI 基础设施建设在资本市场遇冷时面临的融资瓶颈，大客户的长期信用背书（如 OpenAI 合同、英伟达担保）正成为此类项目获取低成本资金的关键，但也使投资方对单一客户履约能力的依赖风险显著上升。

**标签**: `#软银集团`, `#AI数据中心`, `#风险投资`, `#资本运作`, `#人工智能`

---

## 商业洞察与全球视野

<a id="item-biz-insight-1"></a>
### [蚂蚁百灵 Ling-3.3-flash 发布：复杂任务执行与 Token 效率双提升](https://www.infoq.cn/article/2OXBHwpRX0p9QPiGV1Te) ⭐️ 7.0/10

蚂蚁百灵于 12 月 26 日正式开源新一代原生多模态模型 Ling-3.3-flash，其在复杂 Agent 任务执行和 Token 经济性方面取得显著进展。该模型采用混合专家（MoE）架构，总参数量为 5600 亿，支持 100 万 Token 上下文，并可在不增加参数规模的情况下完成多模态处理。根据第三方评测机构 Artificial Analysis（AA）的数据，Ling-3.3-flash 在智能指数（Intelligence Index v5.1.1）中的综合得分从上一代的 30 分提升至 41 分，位居全球开放权重模型第二，并且单任务平均输出 Token 数减少约 27%。

rss · InfoQ中文 · 12月26日 09:54

**「行业背景」** 在 AI 模型日益承担复杂工作流的背景下，开发者关注的核心因素已从简单的任务完成度，扩展到模型在长时间连续工作时对 Token 消耗、响应速度及纠错能力的综合考量。对于以推理效率和性价比为主要卖点的 Flash 系列模型而言，如何在保持低 Token 成本的同时提升任务完成质量，成为此次升级的核心挑战。

**「启示」** 对于国内 AI 产品和初创团队而言，Ling-3.3-flash 的发布展示了在不显著增加参数规模的前提下，通过优化模型架构和任务执行策略来提升复杂 Agent 任务表现的可能性。这一趋势表明，未来的模型竞争将更注重实际工作流中的成本效率与任务完成质量，而非单纯追求评测榜单上的高分。

**标签**: `#模型发布`, `#推理效率`, `#开源模型`, `#蚂蚁集团`, `#Agent`

---

<a id="item-biz-insight-2"></a>
### [诺和诺德 337 调查直击中国多肽供应链](https://www.huxiu.com/article/4917312.html?f=rss) ⭐️ 7.0/10

诺和诺德旗下三家公司向美国国际贸易委员会申请 337 调查，指控 32 家企业侵犯其司美格鲁肽化合物专利，其中 20 家为中国及香港企业，覆盖原料药、CDMO、制剂及分销环节。诺和诺德选择 337 程序而非地方法院诉讼，因其无需对方在美有业务、缺席可径行裁决、且救济直达海关实施排除令。若普遍排除令获支持，其效力不限于列名企业，同品类对美出口均可能被海关拦截。目前涉案专利保护期至 2031 年，而列名企业的司美格鲁肽仿制药均未获 FDA 最终批准，对美销售集中于未获批的复合配制与线上渠道，这正是调查试图封堵的对象。

rss · 虎嗅 · 12月27日 01:38

**「行业背景」** 中国多肽企业此前已面临 FDA 进口警报（66-40）带来的质量合规风险，如圣诺生物因客户退货预计减少 2026 年收入 1.63 亿元，哈尔滨吉象隆也因 FDA 检查问题进入警报名单。本次 337 调查在法律上与 FDA 合规问题相互独立，但两条风险线叠加使对美出口面临专利侵权与质量合规的双重约束。部分企业如诺泰生物已分散市场至巴西、韩国，并获当地认证以对冲单一市场风险。

**「启示」** 对中国医药出海企业而言，仅完成 DMF 备案或 NDC 编码不等于获得合法处方市场订单，专利有效期内的未获批渠道销售才是实际风险点。出海前需进行目标市场专利尽调，并考虑分散市场、质量整改或赴美建厂等组合策略以规避进口环节排除令，而非仅依赖产品合规。

**标签**: `#医药出海`, `#专利诉讼`, `#供应链风险`, `#多肽药物`, `#监管合规`

---
{% endraw %}
