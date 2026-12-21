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

我的研究涵盖 **AI for SE（用 AI 改进软件工程）** 和 **SE for AI（用软件工程方法构建可信的 AI 系统）**。我关注的是，AI 能力和软件自主性的提升在什么条件下能改善软件质量与安全。

软件测试和程序分析是我研究这两个方向的起点。AI 可以从大量项目的设计决策和运行结果中学习，理解同一种设计为什么在某些条件下有效，在另一些条件下却会失效。我希望模型能据此在开发软件时预见人容易忽略的问题。

当智能体开始自主决策时，测试也要随之改变。智能体可以通过不同的路径完成同一任务，最终结果却未必能反映执行过程中发生了什么。分析这些过程，有助于我们判断哪些能力可以通过训练提高，哪些安全要求必须由系统设计来保证。

[![从软件测试、代码模型到自主智能体。AI 从程序行为中学习，智能体的行为又为测试、训练和安全设计提供依据。]({{ site.url }}{{ site.baseurl }}/images/research-overview-zh.svg)]({{ site.url }}{{ site.baseurl }}/images/research-overview-zh.svg)

我的研究获得了 ACM TOSEM 五年杰出论文奖（2026）、ICSE 最佳工业挑战论文奖（2025）、ML4CS 最佳论文奖（2025）和 ICSME 的 IEEE Computer Society TCSE 杰出论文奖（2020）。截至 2026 年 12 月，Google Scholar 统计引用 **1,941 次**，h-index 为 21。

我在卢森堡大学获得博士学位，师从 [Yves Le Traon 教授](https://scholar.google.com.sg/citations?user=DmGlmNEAAAAJ&hl=en&inst=14102473421921925766) 和 [Mike Papadakis 教授](https://scholar.google.com/citations?user=4O3EolUAAAAJ&hl=el&inst=14102473421921925766)，在软件测试方向打下基础。随后我在新加坡管理大学（SMU）任研究科学家，与 [Lingxiao Jiang 教授](https://scholar.google.com.sg/citations?user=0hssXLPZL2YC&hl=en&inst=14102473421921925766) 合作；在南洋理工大学（NTU）任研究员，与 [Yang Liu 教授](https://scholar.google.com.sg/citations?user=_Pvgwd0AAAAJ&hl=en&inst=14102473421921925766) 和 [Yi Li 教授](https://scholar.google.ca/citations?user=B61QIUIAAAAJ) 合作，在新加坡顶尖的软件安全团队工作了四年。目前我担任 Automated Software Engineering 期刊副编辑、ACM TOSEM 评审委员会成员。

> 我持续欢迎优秀的合作者与有志于科研的学生。联系方式：[weima93@gmail.com](mailto:weima93@gmail.com)。

### 最新动态

- **ICSE 2027** 已接收论文 **Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection**，研究如何检测间接提示注入对智能体行为的影响。
- [Exploring Code Analysis: Zero-Shot Insights on Syntax and Semantics with LLMs](https://doi.org/10.1145/3818607) 发表于 **ACM TOSEM**。
- [Effective Fine-tuning for Low-resource Languages: A Case Study of Cangjie](https://doi.org/10.1007/s10664-026-10878-4) 发表于 **EMSE**。
- 论文 [ProCURE: Addressing the Programming Concept Understanding Gap for Code Generation in LLMs via Concept-Aware Consistency Learning](https://doi.org/10.24963/ijcai.2026/529) 被 **IJCAI 2026** 录用。
- 论文 LIMR: Intent-Aware Mashup API Recommendation via LLM-Augmented Multi-Scale Fusion 被 TSC 录用。
- 论文 Towards Secure Program Partitioning for Smart Contracts with LLM's In-Context Learning 被 TSE 录用。
- 受邀担任 **APSEC 2026 程序委员会**委员。
- 受邀担任 **MSR 2027 程序委员会**委员。
- 受邀担任 **ICSE 2027 程序委员会**委员。
- 论文 **Test Selection for Deep Learning Systems** 获 **ACM TOSEM 2026 五年杰出论文奖**。
- 团队工作 **AgentGuard** 获第七届机器学习与网络安全国际会议（**ML4CS 2025**）**最佳论文奖**。
- [Temporal Requirement Formalization Using Large Language Models](https://doi.org/10.1109/saner67736.2026.00099) 被 **SANER 2026** 录用。
- 论文 **Runtime Verification of Tactical Data Link** 获 **ISSRE 2025** 工业赛道**最佳论文提名**。
- 受邀请，加入 **ACM TOSEM 评审委员会**。
- 论文 **Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios** 被 **ICSE 2026** 录用。
- 论文 **Detecting DeFi Fraud with a Graph-Transformer Language Model** 被 **IEEE TIFS** 录用。
- 论文 **MazeBreaker: Multi-Agent Reinforcement Learning for Dynamic Jailbreaking of LLM Security Defenses** 被 **ICSE 2026** 录用。

### 研究方向

#### **🔧 AI for SE · 推进软件工程自动化**

- **程序理解与代码生成**：让模型从代码、测试和设计决策中学习，判断哪些行为必须保留，哪些需要随需求改变。
- **软件测试与分析**：利用历史修改和程序依赖关系，选择有效的测试、降低变异测试成本，并自动生成模糊测试所需的代码。
- **软件安全**：结合领域知识与审计经验，发现并解释智能合约漏洞和软件供应链风险。
- **软件验证**：用语言模型将自然语言需求转化为可检查的规则，验证软件运行行为是否符合预期。

#### **🔒 SE for AI · 保障自主软件安全可靠地运行**

- **AI 系统测试**：在标注资源有限时，选择更有可能暴露模型错误、也更有助于后续训练的输入。
- **代码模型分析**：研究模型能否区分代码写法的变化与程序行为的变化，以及如何提高模型在陌生项目中的表现。
- **智能体行为验证**：检查智能体读取外部信息、调用工具和调整计划时，是否始终遵守用户要求和安全规则。
- **智能体安全设计**：研究如何让智能体灵活调整计划，同时保护数据、维持关键服务，并在出错后安全恢复。

### 软件与 AI 安全研究亮点

- **🔍 智能体安全**：[Beyond Final Code](https://doi.org/10.1145/3744916.3773140) 追踪了 8 个编程智能体处理 500 个 GitHub 问题的过程。ICSE 2027 已接收的论文提出了一种测试方法，通过比较有无隐藏指令时的执行结果，检测访问权限、数据流向和系统状态的变化。
- **🛡️ 智能合约审计**：[iAudit](https://doi.org/10.1109/icse55347.2025.00027) 在检测漏洞的同时解释成因，已集成到 MetaTrust Labs 的 TrustLLM 中。相关研究还涵盖 DeFi 治理和欺诈检测。
- **🔧 自动化测试**：[CKGFuzzer](https://doi.org/10.1109/icse-companion66252.2025.00079) 利用代码知识图谱生成模糊测试驱动程序，[Arash](https://doi.org/10.1145/3811034) 分析测试过程中出现的崩溃。
- **🤖 AI 安全**：[MazeBreaker](https://doi.org/10.1145/3744916.3764558) 通过多智能体强化学习评估大语言模型的安全防御。
- **📦 软件供应链安全**：[AgentGuard](https://doi.org/10.1007/978-981-95-7820-7_5) 和 [ConfuScope](https://doi.org/10.1109/tse.2026.3721700) 研究如何检测软件包混淆风险。

### 工作经历

- 终身教轨助理教授，瑞典布莱金厄理工学院（BTH）（2026 年 5 月 – 至今）
- 研究科学家，新加坡管理大学（2024 年 10 月 – 2026 年 5 月）
- 研究员，南洋理工大学（2022 年 10 月 – 2024 年 10 月）
- 研究助理，卢森堡大学（2022 年 5 月 – 2023 年 9 月）

### 学术服务

- **副编辑**，Automated Software Engineering (Springer)
- **评审委员会**，ACM TOSEM
- **程序委员会**：ICSE 2027、MSR 2027、APSEC 2026、ISSTA 2024
- **审稿人**：TOSEM、TSE、EMSE、JSS、JSA、KNOSYS、ASE NIER

# 论文发表

代表性论文见[论文列表页]({{ site.url }}{{ site.baseurl }}/publications/)；完整列表请见我的 [Google Scholar 主页](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en)。
