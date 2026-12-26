---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 100 条内容中筛选出 12 条重要资讯。

---

**AI 新产品与新玩法**
1. [开源工具 MRNote 整合 Office 与白板，支持 MCP](#item-ai-product-1) ⭐️ 8.0/10
2. [同花顺开源 A 股 Financial-API 供 Agent 调用](#item-ai-product-2) ⭐️ 8.0/10
3. [豆包输入法更新：支持中英混打与气声识别](#item-ai-product-3) ⭐️ 7.0/10
4. [Luma Ray3.2 视频生成四种工作流实操教程](#item-ai-product-4) ⭐️ 7.0/10
5. [Google Antigravity 桌面应用支持简体中文](#item-ai-product-5) ⭐️ 7.0/10
6. [开源项目 Excalimate 支持 AI 生成动态架构图](#item-ai-product-6) ⭐️ 7.0/10

**国内公司与产业动态**
1. [八家 AI 巨头承诺年底前接受外部安全评估](#item-cn-industry-1) ⭐️ 9.0/10
2. [京东注资追觅科技逾 20 亿元](#item-cn-industry-2) ⭐️ 8.0/10
3. [华为干昆智驾公布算力投入及 200 万辆搭载进展](#item-cn-industry-3) ⭐️ 8.0/10
4. [字节跳动 Seed ASR 2.5 登顶语音榜并推出海外 API](#item-cn-industry-4) ⭐️ 8.0/10

**商业洞察与全球视野**
1. [亚马逊 Quick 破解 AI 团队协作困境](#item-biz-insight-1) ⭐️ 7.0/10
2. [AI 提效为何未变利润：美业 SaaS 的归因账本](#item-biz-insight-2) ⭐️ 7.0/10

---

## AI 新产品与新玩法

<a id="item-ai-product-1"></a>
### [开源工具 MRNote 整合 Office 与白板，支持 MCP](https://github.com/mrnote-ai/MRNote) ⭐️ 8.0/10

开源项目 MRNote 是一个将笔记、无限白板、数据库、日历及 Office 文档编辑器整合在同一工作区中的 AI 工具。它允许用户并排查看和就地编辑 Word、Excel、PPT 及 PDF 文件，AI 助手可圈定文件内的段落或单元格进行修改并支持撤销操作。该工具目前已在 GitHub 开源，支持通过 MCP 协议连接 Claude 和 ChatGPT 等主流模型，并具备多人实时协作功能。

telegram · openclaw1024 · 12月25日 02:42

**「项目背景」** MRNote（曾用名 MR Office）定位为 Notion、Miro 和 Microsoft Office 的开源替代方案，旨在解决同一份工作内容分散在不同软件中难以同步的痛点。该项目在浏览器中实现了对 .docx、.xlsx 和 .pptx 等标准文件格式的原样打开与保存，保持了原有的排版格式，并免费提供基础使用。

**「应用建议」** 对于需要同时处理方案文本、数据表格和演示文稿的用户，MRNote 能减少多软件切换与手动同步的成本。通过开放给 AI 模型完整的文件上下文，用户可以直接让 AI 在现有的 Office 文件中执行修改，从而提升办公和创作效率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mr-note.com/en">MR Note (MR Office) — AI notebook and online Office for Word ...</a></li>

</ul>
</details>

**标签**: `#AI 工作区`, `#开源工具`, `#办公效率`, `#MCP 协议`, `#Notion 替代品`

---

<a id="item-ai-product-2"></a>
### [同花顺开源 A 股 Financial-API 供 Agent 调用](https://github.com/Hithink-Tech-Org/Financial-API) ⭐️ 8.0/10

同花顺开源了 Financial-API，专为 AI Agent 提供 A 股数据接入。它支持实盘行情、历史 K 线、涨跌停、个股异动、龙虎榜和热榜查询，覆盖分析与回测的常见数据需求。接入方式包括 API、MCP、Python 和 Agent Skill，可直接配合 Claude、Cursor 等工具使用，已在 GitHub 开源地址提供使用。

telegram · openclaw1024 · 12月25日 04:35

**「解决的问题」** 过去 Agent 获取 A 股数据主要依靠自行爬取和对接多个数据源，成本高且维护困难。该开源 API 将数据获取流程标准化，为开发者提供了一条现成的替代路径。

**「使用建议」** 正在构建金融分析或量化回测类 Agent 的用户可以直接接入该 API，省去自建数据爬取与清洗的成本；需要确认实际调用频率限制和字段完整性后再纳入生产流程。

**标签**: `#AI Agent`, `#金融数据`, `#开源项目`, `#MCP`, `#同花顺`

---

<a id="item-ai-product-3"></a>
### [豆包输入法更新：支持中英混打与气声识别](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=1&amp;sn=217b1e5ad015fad2e8c6a7208e1bd2e3) ⭐️ 7.0/10

豆包输入法近期上线了多项语音交互升级，核心亮点包括支持中英夹杂的“免跳转”混打、可在低音量或“气声”状态下识别的 Whisper 模型，以及对多种方言和离线场景的支持。该功能目前已面向用户开放，免费可用，主要解决了 Vibe Coding 提示词输入效率及日常语音转文字中“AI 味”过重的问题。此外，输入法还集成了 AI 智能整理与 LLM 预测输入，能够将从口语到书面语的转换自动化，并直接清理冗余标点与口语化表达。

rss · 量子位 · 12月25日 03:06

**「产品演进背景」** 豆包输入法作为字节跳动推出的 AI 原生输入法，正试图重构从“脑中念头”到“信息发出”的交互流程。相比传统输入法，此次更新进一步剥离了历史包袱，强调端侧推理与个性化记忆，旨在通过语音输入法抢占用户入口，而非仅是提供工具应用。

**「实战价值」** 对于进行 Vibe Coding 或频繁编写提示词的用户，此更新允许在不切换键盘、不离开当前输入框的情况下直接进行中英文混排的语音编程，显著减少了上下文切换成本。同时，“气声识别”功能让在办公工位或公共场合无需大声朗读即可输入，解决了语音输入法长期受环境噪音限制的痛点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai.guapikeji.com/en/article/doubao-input-method-voice-update">Doubao Input Method Update: Mixed Chinese-English Input ...</a></li>
<li><a href="https://pulseaugur.com/cluster/425927-doubao-input-method-upgrades-voice-input-with-mixed-language-and-ai-integration">Doubao Input Method upgrades voice input with mixed language ...</a></li>

</ul>
</details>

**标签**: `#豆包输入法`, `#语音编程`, `#AI效率工具`, `#输入法更新`

---

<a id="item-ai-product-4"></a>
### [Luma Ray3.2 视频生成四种工作流实操教程](https://www.theai.tw/guide/luma-labs-tutorial) ⭐️ 7.0/10

Luma Labs 当前主力视频生成模型 Ray3.2 提供文生视频、图生视频、修改视频和重构画面四种工作流，目前可在 lumalabs.ai 平台上使用。文生与图生视频不产生声音，配音、音乐与音效需另行处理；修改视频和重构画面则保留原始音讯。官方 FAQ 说明每月点数在每个计费周期重置，未用完的不会累积到下个月，生成失败会退回点数。网站界面为英文，官方文件未说明中文提示词的支援程度，建议使用英文描述画面以更好掌控生成效果。

telegram · aigongjuqbj · 12月25日 06:00

**「背景」** Ray3.2 于 2026 年 6 月 9 日由 Luma 发布，是在娱乐、广告和游戏行业创作者协作下设计的重要更新，旨在提供完整的创作控制能力 \[tool-1-2\]。作为 Ray3 系列的生产级视频模型，Ray3.2 支持在单个片段中使用多达 16 个关键帧，允许导演固定故事节拍、镜头路径和节奏；片段时长可达 20 秒、分辨率 1080p，足以构建完整场景而非拼接碎片 \[tool-1-1\]。在视频到视频的转换方面，Ray 3.2 保留源视频的时长、动作和结构，同时提供改风格、关键帧控制、输出质量、HDR、EXR 和高级条件控制等功能 \[tool-1-3\]。

**「实用建议」** 创作者需注意 Ray3.2 的音轨处理规则：文生和图生视频不包含声音，需后续配音；修改视频和重构画面则保留原始音讯。由于官方未说明中文提示词的支持程度，建议使用英文描述画面以提高可控性；每月点数不累积，避免月底集中使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aifilmhistory.org/entry/luma-ray3-2">Luma Ray3.2 (2026) — AI Film History</a></li>
<li><a href="https://lumalabs.ai/news/introducing-ray-3-2">Luma Introduces Ray3.2 Model &amp; API: Complete Creative Control ...</a></li>
<li><a href="https://lumalabs.ai/learning-center/articles/ray-3-2-video-to-video">Ray 3.2 Video to Video | Luma - lumalabs.ai</a></li>

</ul>
</details>

**标签**: `#Luma Labs`, `#视频生成`, `#AI工具`, `#实操教程`, `#Ray3.2`

---

<a id="item-ai-product-5"></a>
### [Google Antigravity 桌面应用支持简体中文](https://x.com/antigravity/status/2136339492994711864) ⭐️ 7.0/10

Google Antigravity 桌面应用现已完成 30 种语言的本地化，其中包括简体中文。应用启动时会自动匹配系统语言，用户也可在设置中手动切换，且切换过程无需重启。

telegram · zaihuapd · 12月25日 06:30

**「产品背景」** Google Antigravity 是一个 AI 智能体（Agent）平台，此次更新主要面向使用该桌面应用进行开发和协作的用户群体。

**标签**: `#Google Antigravity`, `#AI Agents`, `#中文支持`, `#本地化`, `#工具更新`

---

<a id="item-ai-product-6"></a>
### [开源项目 Excalimate 支持 AI 生成动态架构图](https://github.com/excalimate/excalimate) ⭐️ 7.0/10

开源项目 Excalimate 允许使用 AI 生成可动画的系统架构图，支持直观展示数据流向、服务器通信及 Agent 协作过程。该工具提供 MCP 实时预览功能，并支持导出为 MP4、GIF 及动态 SVG 格式，已上线于 GitHub 平台，免费供开发者获取和使用。

telegram · openclaw1024 · 12月25日 07:32

**「使用背景」** 开发者在利用 AI 辅助系统设计与文档编写时，传统工具通常仅能生成静态流程图。Excalimate 解决了静态图表无法直观表达动态交互过程的痛点，为需要展示复杂系统运行逻辑的开发者提供了一种可动画的新方案。

**「实际影响」** 开发者和内容创作者可以利用该工具将原本静态的系统交互说明替换为带动画的直观展示，更清晰地呈现 Agent 协作或服务器数据流，适合用于技术文档编写及系统架构演示。

**标签**: `#AI工具`, `#开源项目`, `#流程图生成`, `#开发者`, `#AI应用`

---

## 国内公司与产业动态

<a id="item-cn-industry-1"></a>
### [八家 AI 巨头承诺年底前接受外部安全评估](https://www.siliconreport.com/trump-asked-frontier-model-forum-to-hire-lawyers-the-information-reports) ⭐️ 9.0/10

OpenAI、谷歌、Meta、英伟达等八家 AI 开发商承诺在 12 月 31 日前允许外部机构评估其安全控制措施。这项协议由特朗普于 9 月发起，属于自愿性质，且前沿模型论坛周三发布的更新未对逾期行为设定任何罚则。据 The Information 报道，特朗普政府还要求该论坛聘请外部律师以协调合规工作。

telegram · zaihuapd · 12月25日 16:00

**「背景信息」** 该安全评估协议是特朗普政府在 9 月份发起的前沿模型治理举措，目前处于自愿执行阶段。美国政府通过要求论坛聘请外部律师，试图在缺乏强制罚则的情况下加强行业合规的协调性与规范性。

**「行业影响」** 由于协议缺乏逾期罚则，其实际约束力可能有限，这为其他 AI 开发商在制定安全治理策略时提供了合规博弈的参考。美国政府介入协调合规的动作，也向全球 AI 产业信号传递了监管关注度的提升。

**标签**: `#美国AI监管`, `#OpenAI`, `#合规`, `#前沿模型论坛`, `#Meta`

---

<a id="item-cn-industry-2"></a>
### [京东注资追觅科技逾 20 亿元](https://www.tmtpost.com/8253728.html) ⭐️ 8.0/10

12 月 22 日，京东集团官方声明宣布向追觅科技注资以助其纾困，但未披露具体金额。据媒体报道，京东拟按约 50 亿元投前估值投资 20 亿至 30 亿元，形式包括可转债与折价库存采购，且已先行采购约 6 亿元国内库存。追觅目前面临流动性挑战，但其在扫地机器人海外市场具有较强竞争力。

rss · 钛媒体 · 12月26日 02:14

**「背景信息」** 此前，江苏省政府曾希望京东参与追觅纾困，市场传闻苏州政府也计划出资。京东近期正加速布局物理世界运营，通过收购欧洲零售商及建立海外仓网络，寻求从传统电商向智能硬件供应链服务商转型。

**「行业影响」** 京东注资后，追觅全系产品在京东平台销量增长近 7 倍，S50 Pro 扫地机器人成交额环比提升 10 倍，部分产品降价近 50%。此举强化了渠道商在智能硬件产业中的角色，通过资金、渠道与履约能力的深度绑定，提升了品牌出海的确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zaokanbao.com/news/china/202612/2487745.html">下午察： 京 东 出手相助， 追 觅 能缓过来吗？_ 联合早报网</a></li>

</ul>
</details>

**标签**: `#京东`, `#追觅科技`, `#战略投资`, `#智能硬件供应链`

---

<a id="item-cn-industry-3"></a>
### [华为干昆智驾公布算力投入及 200 万辆搭载进展](https://www.tmtpost.com/8252894.html) ⭐️ 8.0/10

在“中国智能出行年度调研”中，罗振宇探访华为云 3D 数据中心并披露华为干昆智驾的技术基础设施数据。官方确认，其云端训练算力在 29 个月内从 2.8 EFLOPS 增长至 60 EFLOPS，规模居国内第一；2026 年相关研发投入超 190 亿元，其中 80 亿元投向算力。公司同时公布，未来五年将额外投入 700 亿至 800 亿元用于云端算力建设。

rss · 钛媒体 · 12月25日 10:20

**「行业背景」** 随着辅助驾驶功能向更多价格带普及，行业竞争重心正从硬件参数转向持续迭代的软件能力与数据闭环。2027 年初，我国《智能网联汽车组合驾驶辅助系统安全要求》及首部 L3/L4 自动驾驶强制性国家标准将相继实施，促使厂商将研发目标向更高安全等级牵引。

**「产业影响」** 华为通过跨品牌技术供应与规模效应，将 200 万辆搭载量及 190 亿公里的真实道路数据转化为研发收益，构建了涵盖算力、算法与安全架构的重资产壁垒，为车企提供了可规模化复用的技术底座选项，抬高了行业在长尾场景验证与持续工程适配方面的门槛。

**标签**: `#华为干昆`, `#智能驾驶算力`, `#研发投入`, `#技术基础设施`

---

<a id="item-cn-industry-4"></a>
### [字节跳动 Seed ASR 2.5 登顶语音榜并推出海外 API](https://mp.weixin.qq.com/s/oUT2aCQ7S3X6TNb9J4rFuQ) ⭐️ 8.0/10

字节跳动于 2026 年 12 月 25 日推出新一代豆包语音识别模型 Seed ASR 2.5。该模型在 Artificial Analysis 非流式语音转文本榜单中以 1.59%的词错率位居第一，较上一代版本增加了 190 多个城市方言和 100 多个语种支持。该模型已通过字节跳动海外云平台 BytePlus 开放离线识别 API，定价为每 1000 分钟 2 美元。

telegram · onemillion\_ai · 12月25日 07:49

**「背景与上下文」** BytePlus 是字节跳动面向海外企业市场的云服务平台，近年来持续扩展其全球基础设施布局，包括在沙特阿拉伯利雅得建立中东和非洲首个公有云区域，以支持其国际业务扩展和 AI 模型服务出海。

**「行业影响」** Seed ASR 2.5 在定价上低于阿里云的 2.82 美元和 ElevenLabs Scribe v3 的 3.33 美元（每 1000 分钟），但高于微软 MAI-Transcribe-2.5 的 1.67 美元，在竞争激烈的国际语音识别 API 市场中展现出价格竞争力，可能对海外语音转写服务提供商形成市场压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spa.gov.sa/en/N2666716">Mobily, BytePlus to Launch BytePlus’s First Public Cloud ...</a></li>
<li><a href="https://serverspotter.com/blog/what-is-byteplus">What Is Byteplus? Features &amp; Pricing (2026) | ServerSpotter</a></li>
<li><a href="https://artificialanalysis.ai/speech-to-text/models/seed-asr">Seed ASR - Artificial Analysis Word Error Rate Index, Speed ...</a></li>
<li><a href="https://lookonchain.com/feeds/87633">ByteDance launches Doubao speech recognition model Seed ASR 2 ...</a></li>

</ul>
</details>

**标签**: `#字节跳动`, `#Seed ASR 2.5`, `#语音识别`, `#技术榜单`, `#API定价`

---

## 商业洞察与全球视野

<a id="item-biz-insight-1"></a>
### [亚马逊 Quick 破解 AI 团队协作困境](https://www.infoq.cn/article/I3Mh73QL55DObF1FUyoB) ⭐️ 7.0/10

文章核心指出，AI 虽提升个人效率但导致协作负担加重，亚马逊内部 AI 助手 Quick 拥有 37 万日活员工，其成功在于将个人经验转化为团队资产。Quick 通过共享工作上下文、可复用的 Skill 和长尾应用快速构建，解决了个人提效无法转化为组织能力的难题。数据显示，高绩效团队分享提示词的比例（67%）远高于普通团队（20%），印证了知识共享的重要性。

rss · InfoQ中文 · 12月25日 09:53

**「背景：个人提效悖论」** 《哈佛商业评论》和 Zapier 调研揭示，员工因 AI 产出质量低（Workslop）反而每周多花 3 小时，且 48% 的人需处理低质输出。这种“个人更快、团队更慢”的现象表明，仅靠工具无法实现效率转化，必须建立团队层面的协作机制。

**「启示：组织资产重构」** 中国企业 AI 落地需从“个人提效”转向“团队能力建设”，将数据、业务规则和工作方法打包为可共享 Skill。关键在于明确分工：业务团队定义问题，技术团队负责治理，避免 AI 使用失控。

**标签**: `#亚马逊`, `#企业AI`, `#团队协作`, `#Quick`, `#工作效率`

---

<a id="item-biz-insight-2"></a>
### [AI 提效为何未变利润：美业 SaaS 的归因账本](https://www.infoq.cn/article/uErhTgt26mbueQtsplB9) ⭐️ 7.0/10

美业 SaaS 公司伊智科技的案例表明，AI 带来的局部效率提升不会自动转化为财务利润，关键在于跨越从工具辅助到组织重构的门槛。作者区分了 AI 增强与 AI 原生组织，指出后者需以可规模化调用的智能为起点重新设计业务与流程。文中提出了一套可归因的财务核算口径，即用 AI 驱动的增量毛利与成本节省减去全部建设与运行投入。该文章是基于演讲整理的案例分析，其中的效率数据与客户反馈为演讲者自述。

rss · InfoQ中文 · 12月25日 09:00

**「行业背景」** 随着企业普遍部署 AI 工具，许多组织面临效率报表良好但利润未动的困境。作者借用电气化历史作类比，认为当前 AI 应用处于早期阶段，仅接入工具而未重组流程。该分析框架强调，企业需从部门级智能体过渡到跨部门协同的经营系统，才能将个人提效转化为组织智能。

**「本土启示」** 中国 AI 创业公司需警惕将提效工具直接等同于业务增长，应建立明确的价值归因指标以衡量投入产出。该案例提供了从确定性小场景切入、通过 90 天节奏验证业务闭环的落地路径，对缺乏明确 SOP 的服务业数字化具有参考价值。

**标签**: `#AI落地`, `#企业数字化转型`, `#美业SaaS`, `#组织效能`, `#商业模型`

---
{% endraw %}
