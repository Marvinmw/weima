---
permalink: /zh/
title: ""
excerpt: "马威，瑞典布莱金厄理工学院软件工程终身教轨助理教授。研究涵盖 AI for SE 与 SE for AI，关注软件质量、网络安全与自主软件系统。"
author_profile: true
lang: zh
---

<p align="right"><a href="{{ site.url }}{{ site.baseurl }}/">English</a></p>

# [马威 (Wei Ma)，博士](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en)

我是瑞典布莱金厄理工学院（BTH）软件工程系的终身教轨助理教授（Associate Senior Lecturer, Tenure Track），也是 **ELLIIT** 研究员。ELLIIT 是瑞典在信息技术与移动通信领域的国家级战略研究平台。

我研究如何让 AI 从软件开发经验中学习，以及如何让使用 AI 的软件安全、可靠地运行。这两个问题把 **AI for SE（用 AI 改进软件工程）** 和 **SE for AI（用软件工程方法构建可信的 AI 系统）** 联系在一起。

同一种设计，在一个系统中运行良好，换到另一个系统中却可能失效。我认为，推进软件工程自动化的关键在于让 AI 理解一种设计为何有效、在什么条件下成立。单个团队能深入了解的项目有限。AI 可以跨项目比较代码、测试和运行结果，发现人们容易忽略的组件间相互作用，进而提出设计方案、生成代码，并验证软件是否满足需求。

这些证据也能告诉我们如何改进 AI。当模型误判程序行为时，它判断出错的情形可以用来指导训练。当智能体依据这些判断采取行动时，我们还需要弄清哪些错误必须通过系统设计来防范。

[![软件质量与安全、代码智能和自主软件。工程经验帮助 AI 设计和验证软件，评估结果指导模型训练与系统设计。]({{ site.url }}{{ site.baseurl }}/images/research-overview-zh.svg)]({{ site.url }}{{ site.baseurl }}/images/research-overview-zh.svg)

### 研究亮点

- **理解哪些代码变化会影响程序行为。** [GraphCode2Vec](https://doi.org/10.1145/3524842.3528456) 结合代码中的词汇和指令间的依赖关系来表示程序。[对 21 个语言模型的研究](https://doi.org/10.1145/3818607)发现，模型即使能识别代码结构，也可能误判程序的运行结果。区分这两种能力也为[代码生成](https://doi.org/10.24963/ijcai.2026/529)研究提供了思路。
- **用评估结果改进模型训练。** [深度学习系统测试](https://doi.org/10.1145/3417330)研究发现，选择模型最不确定的输入，比按神经元覆盖率选择输入能发现更多错误。用这些样本重新训练，模型准确率也提高得更快。
- **用修改历史和程序结构指导测试。** [MuDelta](https://doi.org/10.1109/icse43902.2021.00086) 利用历史修改挑选与本次变更相关的人为错误，检验现有测试能否发现它们。[CKGFuzzer](https://doi.org/10.1109/icse-companion66252.2025.00079) 根据程序结构自动生成测试代码，用多种输入检验软件行为。
- **分别评估发现漏洞和解释成因的能力。** 模型即使找到了漏洞，也可能误判成因。我们在 [iAudit](https://doi.org/10.1109/icse55347.2025.00027) 中分别评估这两种能力，并为审计人员提供可复核的解释。MetaTrust Labs 已将 iAudit 集成到 TrustLLM 中。
- **明确智能体无论采取哪种方案都必须遵守的规则。** [Beyond Final Code](https://doi.org/10.1145/3744916.3773140) 发现，成功的补丁可能掩盖执行过程中的错误。智能体可以用不同方式完成任务，但隐藏指令不应改变谁获得访问权限或数据流向何处。*Compare the Effects, Not the Run*（ICSE 2027 已接收）通过对比有无隐藏指令时操作产生的实际影响来检验这一要求。

**我的长期目标**是为软件自动化与自主性奠定科学基础。我想弄清楚，在什么条件下，AI 能力的提升会改善软件质量，而更大的自主权又会在什么情况下放大错误的后果。我希望由此发现单个团队仅凭自身经验难以总结出的设计原则，并让自主系统在适应环境变化的同时，仍能保持用户所依赖的可靠性和安全性。

我的研究获得了 ACM TOSEM 五年杰出论文奖（2026）、ICSE 最佳工业挑战论文奖（2025）、ML4CS 最佳论文奖（2025）和 ICSME 的 IEEE Computer Society TCSE 杰出论文奖（2020）。截至 2026 年 12 月，Google Scholar 统计引用 **1,941 次**，h-index 为 21。

我在卢森堡大学获得博士学位，师从 [Yves Le Traon 教授](https://scholar.google.com.sg/citations?user=DmGlmNEAAAAJ&hl=en&inst=14102473421921925766) 和 [Mike Papadakis 教授](https://scholar.google.com/citations?user=4O3EolUAAAAJ&hl=el&inst=14102473421921925766)，在软件测试方向打下基础。随后我在新加坡管理大学（SMU）任研究科学家，与 [Lingxiao Jiang 教授](https://scholar.google.com.sg/citations?user=0hssXLPZL2YC&hl=en&inst=14102473421921925766) 合作；在南洋理工大学（NTU）任研究员，与 [Yang Liu 教授](https://scholar.google.com.sg/citations?user=_Pvgwd0AAAAJ&hl=en&inst=14102473421921925766) 和 [Yi Li 教授](https://scholar.google.ca/citations?user=B61QIUIAAAAJ) 合作，在新加坡顶尖的软件安全团队工作了四年。目前我担任 Automated Software Engineering 期刊副编辑、ACM TOSEM 评审委员会成员。

> 我持续欢迎优秀的合作者与有志于科研的学生。联系方式：[weima93@gmail.com](mailto:weima93@gmail.com)。

### 最新动态

- **ICSE 2027** 已接收论文 **Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection**，研究如何检测间接提示注入对智能体行为的影响。
- [Exploring Code Analysis: Zero-Shot Insights on Syntax and Semantics with LLMs](https://doi.org/10.1145/3818607) 发表于 **ACM TOSEM**。
- [Effective Fine-tuning for Low-resource Languages: A Case Study of Cangjie](https://doi.org/10.1007/s10664-026-10878-4) 发表于 **EMSE**。
- 论文 [ProCURE: Addressing the Programming Concept Understanding Gap for Code Generation in LLMs via Concept-Aware Consistency Learning](https://doi.org/10.24963/ijcai.2026/529) 被 **IJCAI 2026** 录用。
- [LIMR: Intent-Aware Mashup API Recommendation via LLM-Augmented Multi-Scale Fusion](https://doi.org/10.1109/tsc.2026.3674665) 被 **TSC** 录用。
- [Towards Secure Program Partitioning for Smart Contracts With LLM's In-Context Learning](https://doi.org/10.1109/tse.2026.3668858) 被 **TSE** 录用。

<details>
<summary style="cursor: pointer; display: list-item;">往期动态（11 条）</summary>
<ul>
<li>受邀担任 <strong>APSEC 2026 程序委员会</strong>委员。</li>
<li>受邀担任 <strong>MSR 2027 程序委员会</strong>委员。</li>
<li>受邀担任 <strong>ICSE 2027 程序委员会</strong>委员。</li>
<li>论文 <strong>Test Selection for Deep Learning Systems</strong> 获 <strong>ACM TOSEM 2026 五年杰出论文奖</strong>。</li>
<li>团队工作 <strong>AgentGuard</strong> 获第七届机器学习与网络安全国际会议（<strong>ML4CS 2025</strong>）<strong>最佳论文奖</strong>。</li>
<li><a href="https://doi.org/10.1109/saner67736.2026.00099">Temporal Requirement Formalization Using Large Language Models</a> 被 <strong>SANER 2026</strong> 录用。</li>
<li>论文 <strong>Runtime Verification of Tactical Data Link</strong> 获 <strong>ISSRE 2025</strong> 工业赛道<strong>最佳论文提名</strong>。</li>
<li>受邀请，加入 <strong>ACM TOSEM 评审委员会</strong>。</li>
<li>论文 <strong>Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios</strong> 被 <strong>ICSE 2026</strong> 录用。</li>
<li>论文 <strong>Detecting DeFi Fraud with a Graph-Transformer Language Model</strong> 被 <strong>IEEE TIFS</strong> 录用。</li>
<li>论文 <strong>MazeBreaker: Multi-Agent Reinforcement Learning for Dynamic Jailbreaking of LLM Security Defenses</strong> 被 <strong>ICSE 2026</strong> 录用。</li>
</ul>
</details>

### 研究方向

#### **🔧 AI for SE · 推进软件工程自动化**

如何让 AI 判断已有的设计经验能否用于陌生项目？我关注从需求生成代码和测试、[将需求转化为运行时检查规则](https://doi.org/10.1109/saner67736.2026.00099)，以及识别[软件供应链风险](https://doi.org/10.1007/978-981-95-7820-7_5)。

#### **🔒 SE for AI · 保障自主软件安全可靠地运行**

智能体调整计划或委派任务时，系统如何继续满足用户要求？我关注如何评估智能体的决策、独立检查关键操作，以及在出错后维持必要服务。

### 工作经历

- 终身教轨助理教授，瑞典布莱金厄理工学院（BTH）（2026 年 5 月 – 至今）
- 研究科学家，新加坡管理大学（2024 年 10 月 – 2026 年 5 月）
- 研究员，南洋理工大学（2022 年 10 月 – 2024 年 10 月）
- 研究助理，卢森堡大学（2022 年 5 月 – 2022 年 9 月）

### 学术服务

- **副编辑**，Automated Software Engineering (Springer)
- **评审委员会**，ACM TOSEM
- **程序委员会**：ICSE 2027、MSR 2027、APSEC 2026、ISSTA 2024
- **审稿人**：TOSEM、TSE、EMSE、JSS、JSA、KNOSYS、ASE NIER

# 论文发表

代表性论文见[论文列表页]({{ site.url }}{{ site.baseurl }}/publications/)；完整列表请见我的 [Google Scholar 主页](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en)。
