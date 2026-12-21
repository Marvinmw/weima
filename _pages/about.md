---
permalink: /
title: ""
excerpt: "Wei Ma, Associate Senior Lecturer in Software Engineering at Blekinge Institute of Technology. Research in AI for SE, SE for AI, software quality and cybersecurity."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
<p align="right"><a href="{{ site.url }}{{ site.baseurl }}/zh/">中文</a></p>

# [Wei Ma, Ph.D.](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en)

I am an **Associate Senior Lecturer (Tenure Track) in Software Engineering at Blekinge Institute of Technology (BTH), Sweden**, and an ELLIIT faculty member. ELLIIT is Sweden's national strategic research environment in IT and mobile communications.

My research connects **AI for Software Engineering (AI for SE)** and **Software Engineering for AI (SE for AI)**. I study when more capable AI and greater software autonomy lead to safer, more reliable systems.

My work began with software testing and program analysis. Across many projects, models can learn from the designs people choose and how the resulting software behaves. I want AI to understand why a design works in one setting and fails in another so it can anticipate problems people miss when building software.

As agents make more decisions on their own, we need to rethink what we test. An agent can take many valid paths to the same result, and the result alone can hide what happened along the way. Studying those decisions helps us identify what to teach the model and which safeguards to build into the system itself.

[![From software testing through code models to autonomous agents. AI learns from program behaviour, and agent behaviour guides testing, training and secure design.]({{ site.url }}{{ site.baseurl }}/images/research-overview.svg)]({{ site.url }}{{ site.baseurl }}/images/research-overview.svg)

My research has received the ACM TOSEM Outstanding Paper Award in 5 Years (2026), the ICSE Best Industry Challenge Paper Award (2025), the ML4CS Best Paper Award (2025) and the IEEE Computer Society TCSE Distinguished Paper Award at ICSME (2020). Google Scholar recorded **1,941 citations** and an h-index of 21 in December 2026.

I earned my Ph.D. at the University of Luxembourg under [Prof. Yves Le Traon](https://scholar.google.com.sg/citations?user=DmGlmNEAAAAJ&hl=en&inst=14102473421921925766) and [Prof. Mike Papadakis](https://scholar.google.com/citations?user=4O3EolUAAAAJ&hl=el&inst=14102473421921925766). I then spent four years in Singapore's software-security research groups — as a Research Scientist at SMU with [Prof. Lingxiao Jiang](https://scholar.google.com.sg/citations?user=0hssXLPZL2YC&hl=en&inst=14102473421921925766), and as a Research Fellow at NTU with [Prof. Yang Liu](https://scholar.google.com.sg/citations?user=_Pvgwd0AAAAJ&hl=en&inst=14102473421921925766) and [Prof. Yi Li](https://scholar.google.ca/citations?user=B61QIUIAAAAJ). I serve as an Associate Editor of *Automated Software Engineering* and on the ACM TOSEM Review Committee.

> I am always open to strong collaborators and motivated students. Reach me at [weima93@gmail.com](mailto:weima93@gmail.com).

### News

- **ICSE 2027** has accepted **Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection** for presentation.
- [Exploring Code Analysis: Zero-Shot Insights on Syntax and Semantics with LLMs](https://doi.org/10.1145/3818607) appeared in **ACM TOSEM**.
- [Effective Fine-tuning for Low-resource Languages: A Case Study of Cangjie](https://doi.org/10.1007/s10664-026-10878-4) appeared in **EMSE**.
- Our paper, [ProCURE: Addressing the Programming Concept Understanding Gap for Code Generation in LLMs via Concept-Aware Consistency Learning](https://doi.org/10.24963/ijcai.2026/529), has been accepted by IJCAI 2026.
- Our paper, LIMR: Intent-Aware Mashup API Recommendation via LLM-Augmented Multi-Scale Fusion, was accepted by TSC.
- One paper, Towards secure program partitioning for smart contracts with LLMs in-context learning, accepted by TSE.
- I am invited as an APSEC 2026 PC member.
- I am invited as an MSR 2027 PC member.
- I am invited as an ICSE 2027 PC member.
- My work, **Test Selection for Deep Learning Systems**, won the ACM TOSEM 2026 Outstanding Paper Award in 5 years.
- Our work, AgentGuard, received the Best Paper Award at the 7th International Conference on Machine Learning for Cyber Security (ML4CS 2025).
- [Temporal Requirement Formalization Using Large Language Models](https://doi.org/10.1109/saner67736.2026.00099) was accepted at **SANER 2026**.
- Our paper, **Runtime Verification of Tactical Data Link**, received a Best Paper nomination at the ISSRE 2025 Industry Track.
- I have joined the ACM TOSEM review committee.
- Our paper, **Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios**, has been accepted by ICSE 2026.
- Our paper, **Detecting DeFi Fraud with a Graph-Transformer Language Model** has been accepted by IEEE Transactions on Information Forensics and Security (TIFS). 
- Our paper, **MazeBreaker: Multi-Agent Reinforcement Learning for Dynamic Jailbreaking of LLM Security Defenses** has been accepted by ICSE 2026.

### Research Interests

#### **🔧 AI for SE · Advancing Automation**

- **Program understanding and code generation.** Teaching models to use code, tests and design decisions to infer which behaviours to preserve when requirements change.
- **Software testing and analysis.** Using past changes and program dependencies to select tests, reduce the cost of mutation testing and generate fuzz drivers.
- **Software security.** Combining domain knowledge and auditing expertise to identify and explain smart contract vulnerabilities and software supply chain risks.
- **Software verification.** Using language models to translate requirements into rules that we can check against a running system.

#### **🔒 SE for AI · Assuring Autonomy**

- **Testing AI systems.** Selecting inputs that expose errors and improve subsequent training when only a limited number of examples can be labelled.
- **Understanding code models.** Studying whether models can distinguish changes in how code is written from changes in what it does, and how they generalise to unfamiliar projects.
- **Verifying agent behaviour.** Checking whether agents follow user instructions and safety rules as they read external content, use tools and revise their plans.
- **Secure agent design.** Designing systems that let agents adapt their plans while protecting data, maintaining essential services and recovering safely from errors.

### Security Highlights

- **🔍 Agent security** · [Beyond Final Code](https://doi.org/10.1145/3744916.3773140) followed eight coding agents across 500 GitHub issues. *Compare the Effects, Not the Run* (ICSE 2027, accepted) compares runs with and without hidden instructions to detect changes in access rights, data flows and system state.
- **🛡️ Smart contract auditing** · [iAudit](https://doi.org/10.1109/icse55347.2025.00027) detects vulnerabilities and explains their causes. MetaTrust Labs integrated it into TrustLLM. Related studies examine DeFi governance and fraud.
- **🔧 Automated testing** · [CKGFuzzer](https://doi.org/10.1109/icse-companion66252.2025.00079) generates fuzz drivers from code knowledge graphs. [Arash](https://doi.org/10.1145/3811034) investigates the causes of crashes during fuzz driver generation.
- **🤖 AI security** · [MazeBreaker](https://doi.org/10.1145/3744916.3764558) uses multi-agent reinforcement learning to evaluate the security defences of language models.
- **📦 Software supply chain security** · [AgentGuard](https://doi.org/10.1007/978-981-95-7820-7_5) and [ConfuScope](https://doi.org/10.1109/tse.2026.3721700) investigate how to detect package confusion risks.

### Academic Appointments

- Associate Senior Lecturer (Tenure Track), Blekinge Institute of Technology (BTH), Sweden (May 2026 – Present)
- Research Scientist, Singapore Management University (Oct. 2024 – May 2026)
- Research Fellow, Nanyang Technological University (Oct. 2022 – Oct. 2024)
- Research Assistant, University of Luxembourg (May 2022 – Sep. 2023)

### Academic Service

- **Associate Editor**, Automated Software Engineering (Springer)
- **Review Committee**, ACM TOSEM
- **Program Committee**: ICSE 2027, MSR 2027, APSEC 2026, ISSTA 2024
- **Reviewer**: TOSEM, TSE, EMSE, JSS, JSA, KNOSYS, ASE NIER

# Publications

Selected work is listed on the [publications page]({{ site.url }}{{ site.baseurl }}/publications/); see my [Google Scholar profile](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en) for the complete list.
