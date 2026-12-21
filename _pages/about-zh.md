---
permalink: /zh/
title: ""
excerpt: ""
author_profile: true
lang: zh
---

<p align="right"><a href="{{ site.url }}{{ site.baseurl }}/">English</a></p>

# [马威 (Wei Ma)，博士](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en)

我是马威，2026 年 5 月加入瑞典布莱金厄理工学院（BTH），现任软件工程副高级讲师（长聘轨），也是 ELLIIT 成员。我的研究结合软件工程、人工智能与网络安全。

我关注一个问题：**当 AI 能力越来越强，软件能自主做的决定越来越多，怎样才能让软件真正变得更可靠、更安全？** 我从两个相互关联的方向研究这个问题。

[论文列表]({{ site.url }}{{ site.baseurl }}/publications/) · [Google Scholar](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en) · [联系我](mailto:wei.ma@bth.se)

## 推进软件开发自动化

代码记录了开发者最终选择的方案。评审记录、测试和运行结果还能帮助我们理解，为什么一个方案在某些条件下有效，换个环境却会出错。我研究如何让 AI 从不同项目中学到这些判断，在设计、编写和测试软件时预见人容易忽略的问题。

一项涵盖 21 个语言模型的[研究](https://doi.org/10.1145/3818607)发现，即使模型能识别代码结构，也常常难以预测程序的运行结果。[ProCURE](https://doi.org/10.24963/ijcai.2026/529) 将相关的编程题放在一起训练，让模型学会判断条件变化时是否需要改变解法。在软件安全方面，iAudit 借鉴审计人员分析漏洞的方式，帮助解释智能合约中的安全问题。

## 保障自主软件安全可靠地运行

智能体可以自行调整计划，但用户的目标和安全要求仍须得到满足。*Beyond Final Code* 追踪了 8 个编程智能体处理 500 个 GitHub 问题的过程，发现成功的补丁也可能掩盖先前的错误。*Compare the Effects, Not the Run* 进一步研究如何在允许多种合理执行路径的同时，检测隐藏指令是否改变了数据流向、访问权限或系统状态。

这些执行记录也能帮助我们改进 AI。反复出现的误解可以用来设计新的训练样本。对于后果难以撤销的操作，还需要研究怎样让系统在执行前独立检查，避免一次判断失误造成损害。

## 近期动态

- **ICSE 2027** 已接收智能体安全测试论文 *Compare the Effects, Not the Run*。
- *Test Selection for Deep Learning Systems* 获 **2026 年 ACM TOSEM 五年杰出论文奖**。
- **IJCAI 2026** 收录 *ProCURE*，**ICSE 2026** 收录 *Beyond Final Code* 和 *MazeBreaker*。
- **SANER 2026** 收录[利用大语言模型将时序要求形式化的研究](https://doi.org/10.1109/saner67736.2026.00099)。

## 学术经历

我在卢森堡大学获得博士学位，师从 [Yves Le Traon 教授](https://scholar.google.com.sg/citations?user=DmGlmNEAAAAJ&hl=en&inst=14102473421921925766) 和 [Mike Papadakis 教授](https://scholar.google.com/citations?user=4O3EolUAAAAJ&hl=el&inst=14102473421921925766)。

### 博士后研究经历

- **新加坡管理大学（SMU）** · 研究科学家（Research Scientist），2024 年 10 月至 2026 年 5 月。与 [Lingxiao Jiang 教授](https://scholar.google.com.sg/citations?user=0hssXLPZL2YC&hl=en&inst=14102473421921925766) 合作开展软件安全研究。
- **南洋理工大学（NTU）** · 研究员（Research Fellow），2022 年 10 月至 2024 年 10 月。与 [Yang Liu 教授](https://scholar.google.com.sg/citations?user=_Pvgwd0AAAAJ&hl=en&inst=14102473421921925766) 和 [Yi Li 教授](https://scholar.google.ca/citations?user=B61QIUIAAAAJ) 合作开展软件安全研究。
- **卢森堡大学** · 博士后研究员，2022 年。

### 获奖论文

- 2026 · ACM TOSEM 五年杰出论文奖 · *Test Selection for Deep Learning Systems*
- 2025 · ICSE 最佳工业挑战论文奖 · *CKGFuzzer*
- 2025 · ML4CS 最佳论文奖 · *AgentGuard*
- 2020 · ICSME 杰出论文奖（IEEE Computer Society TCSE） · *Commit-Aware Mutation Testing*

### 学术服务

- **副编辑**，Automated Software Engineering (Springer)
- **评审委员会**，ACM TOSEM
- **程序委员会**：ICSE 2027、MSR 2027、APSEC 2026、ISSTA 2024
- **审稿人**：TOSEM、TSE、EMSE、JSS、JSA、KNOSYS、ASE NIER
