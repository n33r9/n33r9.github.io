---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======

**Japan Advanced Institute of Science and Technology (JAIST)**, Japan *(Oct 2026 – Sep 2027, expected)*
* M.S. in Information Science (JAIST Collaborative Education Program)
* Thesis: *A Systematic Approach to Lemma Conjecturing in the OTS/CafeOBJ Method*
* Supervisor: Prof. Kazuhiro Ogata; second supervisor: Senior Lecturer Canh Minh Do

**Le Quy Don Technical University (LQDTU)**, Hanoi, Vietnam *(Aug 2025 – 2027, expected)*
* M.S. in Information Security; supervisor: Dr. Anh Viet Phan
* GPA: 8.77/10 after the first year, **ranked 1st in Information Security**
* *Vietnamese 10-point scale; 8.0–8.9 = "Very Good".*

**Le Quy Don Technical University (LQDTU)**, Hanoi, Vietnam *(Aug 2019 – Dec 2024)*
* B.Eng. in Information Security
* GPA: 8.55/10 ("Very Good"), **ranked 2nd in the entire cohort and 1st in Information Security**
* Graduation thesis: *Research on Building Tools to Reverse Packed Windows Portable Executable Files Based on Dynamic Symbolic Execution Method* (supervisor: Dr. Anh Viet Phan)

Research Interests
======

* **Formal verification:** lemma conjecturing, narrowing & unification, LLM-assisted proving, protocol verification
* **Binary analysis:** malware & firmware analysis, vulnerability discovery, symbolic execution, fuzzing
* **AI security** *(prospective)*: adversarial attacks on ML models and LLM-based systems

Publications
======

1. **P. T. Khong**, D. V. Bui, and T. S. Pham, "Zero-Shot PE Malware Detection with Proprietary LLMs – A Conditional Feature-Removal and Inference-Efficiency Study," to appear in *Proceedings of the EAI International Conference on Industrial Networks and Intelligent Systems (INISCOM)*, 2027.<br>
   <small>Benchmarked three proprietary LLMs as zero-shot PE malware detectors; the best reached 99.2–100% F1 on 257 files, matching a Random Forest trained on 500–900 labelled files per class.</small>
2. **P. T. Khong**, "Fusion Deep Learning Models for Quishing Detection," in *Proceedings of the 21st Young Researchers' Scientific Conference*, Le Quy Don Technical University, vol. 3, pp. 2409–2416, 2026.<br>
   <small>Fused image, URL, semantic and runtime features to detect malicious QR codes: 86.7% F1 and 0.93 ROC-AUC on 1M QR images.</small>
3. V. H. Nguyen, L. V. Khuong, D. N. Duong, **P. T. Khong**, V. A. Phan, and N. Shone, "LeqLiv-25: A Ready-to-Use Malware/Benign Dataset for Training Supervised Machine Learning Models," in *Proceedings of the International Conference on Future Data and Security Engineering (FDSE)*, pp. 346–362, 2025.<br>
   <small>Wrote the exploratory analysis and ran image- vs. n-gram-based detection experiments for a 44K-file PE dataset, with Liverpool John Moores University.</small>

Research Experience
======

**Lemma Conjecturing for Protocol Verification**, Ogata Lab, JAIST *(Oct 2026 – Present)*<br>
*Master's thesis; supervisors: Prof. Kazuhiro Ogata, Senior Lecturer Canh Minh Do*
* Proposed applying narrowing and variant-based unification, assisted by LLMs, to all assumptions of a failed proof case to conjecture the missing lemmas; this is the first use of narrowing for lemma discovery.
* Implementing it in Maude and evaluating on the TAS, Qlock and Anderson mutual-exclusion protocols by false cases resolved and human lemmas recovered.

**Unpacking Packed PE Files with Dynamic Symbolic Execution**, JAIST / LQDTU *(2023 – 2024)*<br>
*Research intern, Ogawa Lab, JAIST (Prof. Mizuhito Ogawa); B.Eng. thesis (Dr. Anh Viet Phan)*
* Built an end-to-end unpacker combining BE-PUM OEP detection with a re-implementation of API-Xray import-table reconstruction (USENIX Security '21).
* Produces runnable unpacked executables; recovered IATs and CFGs better than the open-source PyIATRebuild on common packers.

Teaching Experience
======

**Teaching Assistant**, Department of Information Security, LQDTU *(Dec 2024 – Sep 2026)*
* Ran hands-on lab sessions on exploit development and reverse engineering for undergraduate courses.
* Coached the LQDTU team to **3rd place at M\*CTF-International 2025** (attack-defense, MTUCI, Russia).

Achievements & Awards
======

* **JAIST Collaborative Education Program Scholarship**, 1 of 10 Vietnamese students selected *(Oct 2026)*
* **International Cybersecurity Challenge (ICC)**, selected for Team ASEAN *(Nov 2025)*
* **3rd of 218, Capture-the-Flag for Female Youth (ASEAN)**, individual regional CTF *(Jul 2025)*
* **Consolation Prize, ASEAN Student Contest on Information Security (ASCIS)**, national final *(Oct 2023)*
* **1st place, JunctionX Hanoi hackathon** (VNPT challenge, ML-based web application firewall) *(Dec 2021)*

Leadership and Service
======

* **Lead Organiser, MTA CTF 2026**: organised a 5-hour jeopardy CTF with 20+ challenges for 40 students from leading universities in northern Vietnam; invited the challenge authors, authored a pwnable challenge, and handled infrastructure, backups and logistics *(Aug 2026)*
* **Competition Team Lead, MTA Security Club (MSEC)**, LQDTU: led the team to 3rd place at M\*CTF-International 2025 *(Apr 2020 – Present)*

Skills
======

* **Formal Methods:** OTS/CafeOBJ, Maude (narrowing, variant unification), IPSG
* **Binary Analysis:** IDA Pro, Ghidra, x64dbg, pwndbg, pwntools, BE-PUM, Binwalk
* **ML for Security:** fusion deep-learning models, LLM evaluation, dataset construction
* **Programming:** Python, C/C++, Bash
* **Languages:** Vietnamese (native), English (IELTS 7.0)

References
======

* **Prof. Kazuhiro Ogata**, Master's thesis supervisor, JAIST
* **Dr. Anh Viet Phan**, Bachelor's and master's research supervisor, LQDTU
* **Prof. Mizuhito Ogawa**, Research internship supervisor, JAIST (retired)

Contact details available upon request.
