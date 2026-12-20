---
title: "Unpacking Packed PE Files Based on Dynamic Symbolic Execution"
excerpt: "<b>2023 – 2024 · JAIST / LQDTU</b><br/>An end-to-end unpacker combining BE-PUM OEP detection with API-Xray import-table reconstruction. Research internship at Ogawa Lab, JAIST, and B.Eng. thesis."
collection: portfolio
---

**2023 – 2024 · JAIST / LQDTU**
*Research intern with Prof. Mizuhito Ogawa, Ogawa Lab, JAIST (2023); graduation thesis with Dr. Anh Viet Phan*

- Built an end-to-end unpacker by integrating two published techniques: OEP detection via BE-PUM control-flow graphs and graph similarity (prior work at Ogawa Lab), and API-Xray import-table reconstruction (USENIX Security '21), which I re-implemented from the paper.
- Implemented memory dumping at the OEP, resolution of obfuscated API calls, and IAT rebuilding, producing a runnable unpacked executable from a CLI tool.
- In a preliminary evaluation on several common packers, its IAT and CFG recovery outperformed the open-source PyIATRebuild tool.
