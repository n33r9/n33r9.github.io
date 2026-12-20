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

**Japan Advanced Institute of Science and Technology (JAIST)**, Japan — *Oct 2026 – Sep 2027 (expected)*
* M.S. in Information Science (JAIST Collaborative Education Program)
* Thesis: *A Systematic Approach to Lemma Conjecturing in the OTS/CafeOBJ Method*
* Supervisor: Prof. Kazuhiro Ogata; second supervisor: Senior Lecturer Canh Minh Do

**Le Quy Don Technical University (LQDTU)**, Hanoi, Vietnam — *Aug 2025 – 2027 (expected)*
* M.S. in Information Security; supervisor: Dr. Anh Viet Phan
* GPA: 8.77/10 after the first year — **ranked 1st in Information Security**
* *Vietnamese 10-point scale; 8.0–8.9 = "Very Good".*

**Le Quy Don Technical University (LQDTU)**, Hanoi, Vietnam — *Aug 2019 – Dec 2024*
* B.Eng. in Information Security
* GPA: 8.55/10 ("Very Good") — **ranked 2nd in the entire cohort and 1st in Information Security**
* Graduation thesis: *Research on Building Tools to Reverse Packed Windows Portable Executable Files Based on Dynamic Symbolic Execution Method* (supervisor: Dr. Anh Viet Phan)

Research Interests
======

Formal methods and automated reasoning for security: lemma conjecturing from failed proofs with the assistance of LLMs and symbolic reasoning modulo equational theories (narrowing, variant-based unification), verification of mutual-exclusion, security and post-quantum protocols. Binary analysis: malware and firmware analysis, vulnerability discovery and exploitation, combining symbolic execution, taint tracking, program slicing, fuzzing, and machine learning to scale reasoning over complex binaries.

*Prospective interest:* AI security — the security of AI systems themselves (e.g., adversarial attacks on ML models and LLM-based systems).

Publications
======

<p>* lead author</p>
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

**In preparation:** paper on "A Systematic Approach to Lemma Conjecturing in the OTS/CafeOBJ Method", for a formal methods venue, 2027.

Research Experience
======

**Lemma Conjecturing for Protocol Verification** — Ogata Lab, JAIST — *Oct 2026 – Present*<br>
*Master's thesis & Lab Assistant (paid); supervisors: Prof. Kazuhiro Ogata, Senior Lecturer Canh Minh Do*
* Identified the gap left by previous research: contradictions that arise only from several proof assumptions together.
* Proposed a procedure that applies narrowing and variant-based unification to all assumptions of a failed proof case and generalises the contradictions into conjunctive lemmas, with the assistance of LLMs — a first use of narrowing for lemma discovery.
* Designed the Maude implementation and the evaluation on TAS, Qlock and Anderson mutual-exclusion protocols, measured by false cases resolved and human lemmas recovered.

**LLMs for Zero-Shot Malware Detection** [1] — LQDTU — *2026*<br>
*Lead author; supervisor: Dr. Truong Son Pham*
* Built an open-source pipeline turning static-analysis and IDA Pro artefacts of PE files into LLM prompts; benchmarked GPT-5.5, Claude Opus 4.7 and Gemini 3.5 Flash zero-shot on 257 files: Claude and Gemini reached 99.2–100% F1.
* Feature-removal study with bootstrap CIs and McNemar tests: only GPT-5.5 lost recall; a Random Forest needed 500–900 labelled files per class to match the best LLMs.

**Multimodal Quishing Detection** [2] — LQDTU — *2025 – 2026*<br>
*Sole author*
* Extended a Machine Learning course project into a peer-reviewed publication.
* Designed a fusion deep-learning model that detects malicious QR codes from image features, URL structure, semantics and runtime behaviour; on 1M QR images (CIC-Trap4Phish 2025) it reached 86.7% F1 and 0.93 ROC-AUC.

**Malware Dataset for Machine Learning (LeqLiv-25)** [3] — LQDTU — *2025*<br>
*Co-author*
* LeqLiv-25 is a labelled dataset of 27,533 malware and 16,756 benign PE files with grey-scale images, 2-/3-gram features and behaviour reports; joint work with Liverpool John Moores University, UK.
* My contribution: wrote scripts for exploratory data analysis (CFG extraction, malware behaviour, family and file-type statistics) and ran the image- vs. n-gram-based detection experiments.

**Unpacking Packed PE Files Based on Dynamic Symbolic Execution** — JAIST / LQDTU — *2023 – 2024*<br>
*Research intern with Prof. Mizuhito Ogawa, Ogawa Lab, JAIST (2023); graduation thesis with Dr. Anh Viet Phan*
* Built an end-to-end unpacker by integrating two published techniques: OEP detection via BE-PUM control-flow graphs and graph similarity (prior work at Ogawa Lab), and API-Xray import-table reconstruction (USENIX Security '21), which I re-implemented from the paper.
* Implemented memory dumping at the OEP, resolution of obfuscated API calls, and IAT rebuilding, producing a runnable unpacked executable from a CLI tool.
* In a preliminary evaluation on several common packers, its IAT and CFG recovery outperformed the open-source PyIATRebuild tool.

Teaching Experience
======

**Teaching Assistant**, Department of Information Security, LQDTU — *Dec 2024 – Sep 2026*
* Assisted in undergraduate cybersecurity courses; ran hands-on lab sessions on exploit development and reverse engineering.
* Coached the LQDTU team MSEC_ForSociety to **3rd place at M\*CTF-International 2025**, an international attack-defense competition hosted by MTUCI, Russia.

Achievements
======

* **International Cybersecurity Challenge (ICC)** — selected for Team ASEAN — *Nov 2025*
* **3rd of 218, Capture-the-Flag for Female Youth (ASEAN)** — *Jul 2025*<br>
  Individual regional CTF organised by AJCCBC, Thailand's National Cyber Security Agency, Switzerland and FIRST.
* **JAIST Collaborative Education Program Scholarship** — *Oct 2026*<br>
  1 of 10 Vietnamese students selected after interview; covers the entrance fee (JPY 282,000) and one year of tuition (JPY 535,800).
* **Consolation Prize, ASEAN Student Contest on Information Security (ASCIS)** — *Oct 2023*<br>
  Vietnam national final, team MSEC_ADC; 4th in the jeopardy qualifying round.
* **1st place, JunctionX Hanoi hackathon – VNPT challenge** — *Dec 2021*<br>
  Built a machine-learning web application firewall.

Leadership and Service
======

* **Executive Committee Member, Vietnamese At JAIST** — *Oct 2026 – Present*<br>
  Organise cultural and sports events for the Vietnamese community at JAIST.
* **Lead Organiser, MTA CTF 2026** (Students with Information Security) — *Aug 2026*<br>
  Designed the challenge set and ran the competition infrastructure for a 5-hour jeopardy CTF with 20+ challenges and 40 students from leading universities in northern Vietnam.
* **Competition Team Lead, MTA Security Club (MSEC)**, LQDTU — *Apr 2020 – Present*<br>
  Led club teams to 1st place in Group B (2026) and 4th place in Group A attack-defence (2025) at the Vietnam Student Cybersecurity Competition (CSCV) national final, and 3rd place at M\*CTF-International 2025.
* **Executive Board Member, MTA English Club & MTA Volunteer Club** — *2020 – 2024*

Skills
======

* **Formal Methods:** OTS/CafeOBJ proof scores, Maude (narrowing, variant-based unification), IPSG
* **Binary Analysis:** BE-PUM (DSE), IDA Pro, Ghidra, x64dbg, gdb/pwndbg, pwntools, Binwalk
* **ML for Security:** deep-learning fusion models, LLM evaluation, dataset construction
* **Programming:** Python, C/C++, Bash
* **Languages:** Vietnamese (native), English (IELTS 7.0 – Feb 2025)

References
======

* **Prof. Kazuhiro Ogata** — Master's thesis supervisor, JAIST
* **Dr. Anh Viet Phan** — Bachelor's and master's research supervisor, LQDTU
* **Prof. Mizuhito Ogawa** — Research internship supervisor, JAIST (retired)

Contact details available upon request.
