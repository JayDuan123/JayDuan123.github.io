---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# About Me

Hi, I am **Jay Yixuan Duan**.

I am a junior student at the **University of Wisconsin-Madison**. I am working with Professor [Wei Qiu](https://profiles.rice.edu/faculty/wei-qiu), [Hanwen Xu](https://scholar.google.com/citations?user=HwO7L5sAAAAJ&hl=zh-CN), [Lei Hou](https://scholar.google.com/citations?user=gwHifcYAAAAJ&hl=en), and [Sadeer Al-Kindi](https://vivo.weill.cornell.edu/display/cwid-saa2025). My work focuses on biomedical foundation models, interpretable AI, multi-omics integration, and AI for precision health. I am going to apply for 27 Fall PHD in Computer Science, Computational Biology and Bioinformatics.

<span class='anchor' id='-edu'></span>

# 🎓 Education

<img class="svg" src="/images/uw-madison-logo.png" width="45pt"> <span style="color: #c5050c;">**University of Wisconsin-Madison**</span>
<br>
- *Expected to Graduate in May 2027*, Bachelor of Science in Computer Science
- GPA: 3.88 / 4.0
- Relevant Coursework: Data Structures and Algorithms, Deep Learning, Artificial Intelligence, Big Data Systems, Human Computer Interaction, Advanced Natural Language Processing, Molecules to Life and Science
<span class='anchor' id='-research'></span>

# 🚀 Research Focus

<div class="research-focus">
  <details name="research-focus" open>
    <summary>Interpret biomedical foundation models</summary>
    <p class="research-focus-flow">ECG signals → Model activations → Clinical concepts</p>
    <p>I extract features linked to clinically meaningful ECG patterns and measure how consistently different foundation models represent them.</p>
    <p><a href="#pub-cadence">CADENCE</a> · <a href="#pub-ecg-interpbench">ECG-InterpBench</a></p>
  </details>
  <details name="research-focus">
    <summary>Verify multimodal medical reasoning</summary>
    <p class="research-focus-flow">Medical evidence → Reasoning steps → Verification</p>
    <p>I check pathology reasoning against cell-level measurements and use documented detection failures to guide and test model revisions.</p>
    <p><a href="#pub-hermes">HERMES</a> · <a href="#pub-lantern">LANTERN</a></p>
  </details>
  <details name="research-focus">
    <summary>Evaluate AI in clinical workflows</summary>
    <p class="research-focus-flow">Clinical cases → Multistep decisions → Assessment</p>
    <p>I build benchmarks from real tumor board discussions and simulate rare-disease encounters to evaluate how models reason as evidence changes.</p>
    <p><a href="#pub-opentumorboard">OpenTumorBoard</a></p>
  </details>
</div>

<span class='anchor' id='-news'></span>

# News

- **CADENCE** was accepted to the KDD 2027 AI for Science Track. [[arXiv]](https://arxiv.org/abs/2607.25244)

<span class='anchor' id='-pub'></span>

# 📖 Publications

<div class='paper-box' id='pub-cadence'><div class='paper-box-image'><div><div class="badge">KDD 2027</div><img src='/images/cadence.png?v=a1918366' alt="CADENCE pipeline" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**CADENCE: A Cardiac Atom Dictionary for Interpretable Neural Concept Extraction from ECG Foundation Models**

`Yixuan Duan`, Arjun Naik, Sadeer Al-Kindi, Wei Qiu

Accepted, KDD 2027 AI for Science Track. [[arXiv]](https://arxiv.org/abs/2607.25244)

- Built a dictionary of interpretable "cardiac atoms" to decompose the internal representations of ECG foundation models.
- Extracted human-understandable neural concepts from learned features and linked them to clinically meaningful cardiac patterns.
- Enabled interpretable analysis and concept-level probing of ECG foundation model representations.
</div>
</div>

<div class='paper-box' id='pub-lantern'><div class='paper-box-image'><div><div class="badge">2026</div><img src='/images/lantern.png' alt="LANTERN framework for learning from missed lesions" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**Can Its Own Misses Teach an MLLM to Find Small Brain Metastases?**

`Yixuan Duan`, Kexin Geng, Hanwen Xu<sup>†</sup>, Wei Qiu<sup>†</sup>

<small><sup>†</sup> Co-last authors.</small>

Preprint, arXiv:2611.33836, 2026. [arXiv](https://arxiv.org/abs/2611.33836)

- Introduced LANTERN, a framework that uses the causes of missed lesions to guide successive revisions to a multimodal model and its reading protocol.
- Raised lesion sensitivity from 75% to 94% at one false positive per scan on BraTS-MET.
</div>
</div>

<div class='paper-box' id='pub-hermes'><div class='paper-box-image'><div><div class="badge">2026</div><img src='/images/hermes.png' alt="HERMES training and benchmarking overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**Beyond Final Answers: Interpretable Tumor Immune Microenvironment Reasoning from H&amp;E and mIF**

`Yixuan Duan`, Kexin Geng, Hanwen Xu<sup>†</sup>, Wei Qiu<sup>†</sup>

<small><sup>†</sup> Co-last authors.</small>

Preprint, arXiv:2611.26794, 2026. [arXiv](https://arxiv.org/abs/2611.26794)

- Introduced HERMES, a model that uses paired H&amp;E and multiplex immunofluorescence images to quantify the tumor immune microenvironment.
- Used cell-level measurements to verify intermediate reasoning steps and reached 84.5% average accuracy across four colorectal cancer tasks.
</div>
</div>

<div class='paper-box' id='pub-opentumorboard'><div class='paper-box-image'><div><div class="badge">2026</div><img src='/images/opentumorboard-cover.png' alt="OpenTumorBoard benchmark overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**OpenTumorBoard: A Real-World Benchmark of Multidisciplinary Tumor Board Discussion Trajectories**

Anqi Li<sup>*</sup>, Zhixuan Ge<sup>*</sup>, `Yixuan Duan`<sup>*</sup>, Jiarong Qian, Chi-Yu Chen, MingYu Lu, Huan-Yu Hsu, Yu Gu, Yue Guo, Sheng Wang, Wei Qiu<sup>†</sup>, Hanwen Xu<sup>†</sup>

<small><sup>*</sup>Equal contribution. <sup>†</sup> Co-last authors.</small>

Preprint, arXiv:2609.32810, 2026. [arXiv](https://arxiv.org/abs/2609.32810)

- Built a real-world benchmark from multidisciplinary tumor board discussions with multimodal clinical observations and longitudinal patient histories.
- Evaluated LLMs in specialist-turn response and full board-simulation settings for clinically grounded cancer decision-making.
- Supported benchmark construction and analysis for model adaptation, clinical-equivalence scoring, and consensus-alignment evaluation.
</div>
</div>

<div class='paper-box' id='pub-ecg-interpbench'><div class='paper-box-image'><div><div class="badge">2026</div><img src='/images/ecg-interpbench.png' alt="ECG-InterpBench overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**ECG-InterpBench: Benchmarking the Interpretability of ECG Foundation Models with Matched-Scale Sparse Autoencoders**

`Yixuan Duan`, Wei Qiu

Plan to submit to ACL ARR. [[arXiv]](https://arxiv.org/abs/2607.27404)

- Proposed a capacity-controlled benchmark that compares representation-level interpretability across six frozen ECG foundation models under a matched sparse-autoencoder protocol.
- Built a 450-cell matched-scale interpretability atlas over five encoder depths, five dictionary widths, and three seeds, with leakage-controlled metrics for sparse reconstruction fidelity, single-feature clinical concept accessibility and coverage (49 ECG measurements), and cross-seed reproducibility.
- Provided robust comparisons using patient- and design-level uncertainty, sparsity sensitivity, and an external MIMIC-IV-ECG replication.
</div>
</div>

<span class='anchor' id='-experience'></span>

# 💻 Research Experience

<img class="svg" src="/images/rice.png" width="45pt"> <span style="color: #00205b;">**Rice University**</span>
<br>
*Feb. 2026 - Present*, Worked with Professor Wei Qiu
<br>
ECG Foundation Models · Sparse Autoencoders · Interpretability

<img class="svg" src="/images/Cornell.png" width="60pt"> <img class="svg" src="/images/methodist.png" width="60pt"> <span style="color: #b31b1b;">**Weill Cornell Medicine & Houston Methodist Hospital**</span>
<br>
*May 2026 - Present*, Worked with Sadeer Al-Kindi
<br>
Echocardiography · ECG · Interpretability · Foundation Models

<img class="svg" src="/images/logo-bu.svg" width="75pt"> <span style="color: #cc0000;">**Boston University**</span>
<br>
*Jan. 2026 - Present*, Worked with Professor Lei Hou
<br>
Multi-omics Integration · scATAC-seq · DNA Methylation

<img class="svg" src="/images/szbl.png" width="85pt"> <span style="color: #1765ad;">**Shenzhen Bay Laboratory**</span>
<br>
*Jun. 2025 - Aug. 2025*, Worked with Dr. Chao Wang
<br>
Glycan–Protein Binding · Molecular Modeling

<span class='anchor' id='-skills'></span>

# 💪 Skills

- Linux, Python, R, Java, SQL
- ECG and PPG analysis, RNA-seq, scRNA-seq, scATAC-seq, DNA methylation

<span class='anchor' id='-award'></span>

# 🏆 Awards

- 2026 UW-Madison Dean's List
- 2026 UW-Madison Undergraduate Summer Award
