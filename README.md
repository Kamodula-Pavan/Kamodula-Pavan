# Hi, I'm Pavan Kamodula 👋

**AI / Computer Vision Engineer** — deep learning research, robust model evaluation, and deployable vision systems.

M.S. student, Electro-Optical Engineering, **National Formosa University**, Taiwan (Feb 2025 – Jan 2027) · Research Assistant, AI R&D lab
B.Tech, Artificial Intelligence and Data Science, JNTU Kakinada, India (2024)

💼 Open to AI / ML / Computer Vision roles **worldwide** from **February 2027**, ready to relocate
🌐 **Portfolio: [kamodula-pavan.github.io](https://kamodula-pavan.github.io)** · 📫 kamodulapavan@gmail.com · [LinkedIn](https://www.linkedin.com/in/pavan-kamodula-8b8108295)  
📄 **Resume:** [English (PDF)](https://kamodula-pavan.github.io/resume/Pavan_Kamodula_Resume.pdf) · [中文履歷 (PDF)](https://kamodula-pavan.github.io/resume/Pavan_Kamodula_Resume_zh-TW.pdf)

[![Portfolio](https://img.shields.io/badge/Portfolio-kamodula--pavan.github.io-0B6B61?style=for-the-badge)](https://kamodula-pavan.github.io)

---

## ⭐ Featured work

### 🔐 [Mamba-INN Stego: Invertible Multimodal Biometric Steganography](https://github.com/Kamodula-Pavan/mamba-multimodal-steganography) — *Master's thesis*
An invertible network that hides a **face, a fingerprint and a retinal image in one 256×256 photo (10 bits per pixel)** and recovers all three after noise, dropout, cropout or JPEG. Thesis: *An Invertible, Robust Steganography Network Based on a Mamba Unified Framework for Multimodal Face, Fingerprint, and Retinal Secret Data Steganography* (2026).
- New coupling subnet with a **VMamba-style SS2D (selective state-space) branch**: best stego quality among robust models (LPIPS 0.158 vs 0.195 CNN, 0.199 HiNet-style) with **1.01M parameters and 2.5× fewer FLOPs** than the CNN baseline
- Recovered faces are **100% verifiable by ArcFace** under noise, dropout and cropout. Significantly better than the CNN in 30 of 38 Holm-corrected paired tests (160 images, 4 seeds)
- Full security audit: real JPEG, SourceAFIS fingerprint matching, SRNet steganalysis
- `PyTorch` `Mamba / SSM` `invertible networks` `LPIPS` `ArcFace` `statistical testing`

<img src="https://raw.githubusercontent.com/Kamodula-Pavan/mamba-multimodal-steganography/main/assets/architecture.svg" alt="Mamba-INN architecture" width="720">

### 🤖 [PCB-AOI Assistant](https://github.com/Kamodula-Pavan/pcb-aoi-assistant) — *LLM / VLM*
Optical-inspection assistant: a vision-language model explains each defect, and a RAG assistant answers operators' questions with cited sources.
- **Qwen3-VL** reads the tested board, the reference and a change map, and answers in a fixed **JSON schema**; 4 prompt variants compared
- Bilingual (EN/中文) **RAG** over procedures and a SQLite defect log, with a structured-output planner; invented citations are removed
- Detector underneath: **94.9% mAP** on all 500 DeepPCB test boards, **15 ms** per board on CPU
- `Qwen3-VL` `Ollama` `vLLM` `RAG` `prompt engineering` `FastAPI` `Docker`

### 🧩 [AI Optical Inspection](https://github.com/Kamodula-Pavan/ai-optical-inspection)
Training-free golden-template **AOI**: ECC alignment, tolerance-band comparison and topology rules for 6 PCB defect types.
- **0.93 localisation F-score** at **27 ms per image** on one CPU thread, with no training data
- An ablation shows alignment holds 0.80 F-score under 6 px misregistration, versus 0.10 without it
- `OpenCV` `image registration` `morphology`

### 🔍 [Industrial Defect Detection API](https://github.com/Kamodula-Pavan/Industrial-defect-detection-API)
YOLO11 detector for 6 types of PCB defects, served as a **FastAPI** service in **Docker** with tests and CI.
- **0.95 mAP@0.5** and **0.92 F-score** on the 500-image DeepPCB test set, with the threshold tuned on validation only
- Single, batch and annotated-image endpoints with PASS/FAIL verdicts
- `Ultralytics YOLO11` `FastAPI` `Docker` `GitHub Actions` `pytest`

### Other research (lab projects, code on request)
- **Federated-learning ICMP flood detection for industrial control systems.** ADASYN balancing across clients on Edge-IIoT, CIC-IoT 2023 and CIC-IDS 2017 · `TensorFlow` `Federated Learning`
- **Deep feature matching pipeline.** SuperPoint / DISK + LightGlue correspondences · `PyTorch` `OpenCV`

---

## 🛠️ Skills

| | |
|---|---|
| **Deep learning** | PyTorch, TensorFlow/Keras, state-space models (Mamba), invertible networks, YOLO, federated learning |
| **Computer vision** | OpenCV, detection, feature matching (LightGlue), image registration, biometrics (face, fingerprint, retina) |
| **Evaluation** | multi-seed experiments, ablations, paired statistical tests, robustness and security audits |
| **Engineering** | Python, C/C++, FastAPI, Docker, GitHub Actions, pytest, Linux GPU servers, Git |
| **AI-assisted development** | LLM coding assistants and agents for prototyping, literature review, experiment automation and documentation |

**Languages:** English (professional) · 中文 (beginner)
