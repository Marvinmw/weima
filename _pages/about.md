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

I study how AI can learn from software development and how we can build reliable, secure systems that use AI. These two questions connect **AI for Software Engineering (AI for SE)** and **Software Engineering for AI (SE for AI)**.

A design that works well in one system may fail in another. I believe the next advance in software automation will come from teaching AI to recognise *why* a design works and *when* its assumptions hold. By comparing code, tests and behaviour across more projects than any one team could study, AI could uncover interactions that people overlook and use that knowledge to propose designs, generate code and check that the software meets its requirements.

The same evidence can teach us where AI needs to improve. When a model misjudges how a program will behave, the cases it gets wrong can guide its training. When an agent acts on that judgement, we also need to know which mistakes the software must prevent by design.

[![Software quality and security, code intelligence and autonomous software. Engineering experience guides AI. Evaluation informs training and system design.]({{ site.url }}{{ site.baseurl }}/images/research-overview.svg)]({{ site.url }}{{ site.baseurl }}/images/research-overview.svg)

### Research Highlights

- **Learning when a change in code matters.** [GraphCode2Vec](https://doi.org/10.1145/3524842.3528456) represents code using both its words and the dependencies between instructions. A [study of 21 language models](https://doi.org/10.1145/3818607) found that models could recognise code structure yet struggle to predict how a program would behave. This distinction also informs work on [code generation](https://doi.org/10.24963/ijcai.2026/529).
- **Using evaluation to improve learning.** In [deep learning systems](https://doi.org/10.1145/3417330), selecting inputs that models were uncertain about exposed more errors than selecting them by neuron coverage. Retraining on those inputs also improved accuracy faster.
- **Using software history and structure to guide testing.** [MuDelta](https://doi.org/10.1109/icse43902.2021.00086) learns from past changes to identify which artificial faults are most useful for assessing tests of a new change. [CKGFuzzer](https://doi.org/10.1109/icse-companion66252.2025.00079) uses program structure to generate the code needed to exercise software with a wide range of inputs.
- **Separating a security finding from its explanation.** A model can identify a vulnerability and still get the cause wrong. In [iAudit](https://doi.org/10.1109/icse55347.2025.00027), we assessed these abilities separately and gave auditors an explanation they could check. MetaTrust Labs integrated iAudit into TrustLLM.
- **Checking what must hold across different plans.** [Beyond Final Code](https://doi.org/10.1145/3744916.3773140) found that a successful patch can hide earlier errors. An agent can take many valid paths, but a hidden instruction should never change who gains access or where data goes. *Compare the Effects, Not the Run* (accepted at ICSE 2027) tests this by comparing the effects of runs with and without the instruction.

**My long-term goal** is to build the scientific foundations of software automation and autonomy. I want to understand when better AI leads to better software and when greater autonomy magnifies the consequences of a mistake. The answers should help us discover design principles that no single team could infer from its own experience and build systems that can adapt to changing conditions while preserving the reliability and security people depend on.

My research has received the ACM TOSEM Outstanding Paper Award in 5 Years (2026), the ICSE Best Industry Challenge Paper Award (2025), the ML4CS Best Paper Award (2025) and the IEEE Computer Society TCSE Distinguished Paper Award at ICSME (2020). Google Scholar recorded **1,941 citations** and an h-index of 21 in December 2026.

I earned my Ph.D. at the University of Luxembourg under [Prof. Yves Le Traon](https://scholar.google.com.sg/citations?user=DmGlmNEAAAAJ&hl=en&inst=14102473421921925766) and [Prof. Mike Papadakis](https://scholar.google.com/citations?user=4O3EolUAAAAJ&hl=el&inst=14102473421921925766). I then spent four years in Singapore's software-security research groups — as a Research Scientist at SMU with [Prof. Lingxiao Jiang](https://scholar.google.com.sg/citations?user=0hssXLPZL2YC&hl=en&inst=14102473421921925766), and as a Research Fellow at NTU with [Prof. Yang Liu](https://scholar.google.com.sg/citations?user=_Pvgwd0AAAAJ&hl=en&inst=14102473421921925766) and [Prof. Yi Li](https://scholar.google.ca/citations?user=B61QIUIAAAAJ). I serve as an Associate Editor of *Automated Software Engineering* and on the ACM TOSEM Review Committee.

> I am always open to strong collaborators and motivated students. Reach me at [weima93@gmail.com](mailto:weima93@gmail.com).

### News

- **ICSE 2027** has accepted **Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection** for presentation.
- [Exploring Code Analysis: Zero-Shot Insights on Syntax and Semantics with LLMs](https://doi.org/10.1145/3818607) appeared in **ACM TOSEM**.
- [Effective Fine-tuning for Low-resource Languages: A Case Study of Cangjie](https://doi.org/10.1007/s10664-026-10878-4) appeared in **EMSE**.
- [ProCURE: Addressing the Programming Concept Understanding Gap for Code Generation in LLMs via Concept-Aware Consistency Learning](https://doi.org/10.24963/ijcai.2026/529) was accepted at **IJCAI 2026**.
- [LIMR: Intent-Aware Mashup API Recommendation via LLM-Augmented Multi-Scale Fusion](https://doi.org/10.1109/tsc.2026.3674665) was accepted by **TSC**.
- [Towards Secure Program Partitioning for Smart Contracts With LLM's In-Context Learning](https://doi.org/10.1109/tse.2026.3668858) was accepted by **TSE**.

<details>
<summary style="cursor: pointer; display: list-item;">Earlier news (11)</summary>
<ul>
<li>I am invited as an APSEC 2026 PC member.</li>
<li>I am invited as an MSR 2027 PC member.</li>
<li>I am invited as an ICSE 2027 PC member.</li>
<li>My work, <strong>Test Selection for Deep Learning Systems</strong>, won the ACM TOSEM 2026 Outstanding Paper Award in 5 years.</li>
<li>Our work, AgentGuard, received the Best Paper Award at the 7th International Conference on Machine Learning for Cyber Security (ML4CS 2025).</li>
<li><a href="https://doi.org/10.1109/saner67736.2026.00099">Temporal Requirement Formalization Using Large Language Models</a> was accepted at <strong>SANER 2026</strong>.</li>
<li>Our paper, <strong>Runtime Verification of Tactical Data Link</strong>, received a Best Paper nomination at the ISSRE 2025 Industry Track.</li>
<li>I have joined the ACM TOSEM review committee.</li>
<li>Our paper, <strong>Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios</strong>, has been accepted by ICSE 2026.</li>
<li>Our paper, <strong>Detecting DeFi Fraud with a Graph-Transformer Language Model</strong> has been accepted by IEEE Transactions on Information Forensics and Security (TIFS).</li>
<li>Our paper, <strong>MazeBreaker: Multi-Agent Reinforcement Learning for Dynamic Jailbreaking of LLM Security Defenses</strong> has been accepted by ICSE 2026.</li>
</ul>
</details>

### Research Interests

#### **🔧 AI for SE · Advancing Automation**

How can AI tell when a design will work in an unfamiliar project? My interests include generating code and tests from requirements, [turning requirements into runtime checks](https://doi.org/10.1109/saner67736.2026.00099) and identifying [software supply chain risks](https://doi.org/10.1007/978-981-95-7820-7_5).

#### **🔒 SE for AI · Assuring Autonomy**

How can software meet user requirements as agents revise plans or delegate work? I study how to evaluate their decisions, independently check critical actions and keep essential services running when errors occur.

### Academic Appointments

- Associate Senior Lecturer (Tenure Track), Blekinge Institute of Technology (BTH), Sweden (May 2026 – Present)
- Research Scientist, Singapore Management University (Oct. 2024 – May 2026)
- Research Fellow, Nanyang Technological University (Oct. 2022 – Oct. 2024)
- Research Assistant, University of Luxembourg (May 2022 – Sep. 2022)

### Academic Service

- **Associate Editor**, Automated Software Engineering (Springer)
- **Review Committee**, ACM TOSEM
- **Program Committee**: ICSE 2027, MSR 2027, APSEC 2026, ISSTA 2024
- **Reviewer**: TOSEM, TSE, EMSE, JSS, JSA, KNOSYS, ASE NIER

# Publications

Selected work is listed on the [publications page]({{ site.url }}{{ site.baseurl }}/publications/); see my [Google Scholar profile](https://scholar.google.com/citations?user=ZubTNs0AAAAJ&hl=en) for the complete list.
