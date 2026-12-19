# Hi, I'm Pavan Kamodula

**AI / Computer Vision Engineer** · M.S. in Artificial Intelligence, National Formosa University, Taiwan (graduating January 2027)

I build computer-vision systems for **industrial inspection**, from model training
and honest evaluation to a deployable API. I'm also a Research Assistant working on
robust deep-learning steganography.

📍 Taiwan · 💼 Open to AI / ML / Computer Vision engineering roles from February 2027 ·
[LinkedIn](https://www.linkedin.com/in/pavan-kamodula-8b8108295)

---

## Featured projects

### 🔍 [Industrial Defect Detection API](https://github.com/Kamodula-Pavan/Industrial-defect-detection-API)
YOLO11 detector for 6 types of PCB defects, served as a production-style **FastAPI** service in **Docker** with tests and CI.
- **0.95 mAP@0.5** on the 500-image DeepPCB test set · 0.92 F-score at a validation-tuned threshold
- REST endpoints for single, batch and annotated-image inference, with PASS/FAIL verdicts
- `PyTorch` `Ultralytics YOLO11` `FastAPI` `Docker` `GitHub Actions` `pytest`

### 🧩 [AI Optical Inspection](https://github.com/Kamodula-Pavan/ai-optical-inspection)
Training-free golden-template AOI: ECC alignment, tolerance-band comparison and topology rules that classify opens, shorts, mousebites, spurs, spurious copper and pin-holes.
- **0.93 localisation F-score**, 0.84 with the correct class, on the DeepPCB test set
- **27 ms per image** on a single CPU thread, with no training data and no GPU
- An ablation shows why alignment matters: 0.80 vs 0.10 F-score under 6 px misregistration
- `OpenCV` `NumPy` `image registration` `morphology`

### 🔐 [Multimodal Biometric Steganography](https://github.com/Kamodula-Pavan/mamba-multimodal-steganography) · *research in progress*
Master's research on an invertible, robust steganography network built on a Mamba
(state-space model) framework, for face, fingerprint and retinal data.

---

## Skills

**ML / CV:** PyTorch · Ultralytics YOLO · OpenCV · object detection · image registration · model evaluation
**Engineering:** Python · FastAPI · Docker · GitHub Actions CI · pytest · Git
**Research:** state-space models (Mamba) · steganography · reproducible experiments

## Experience

**Research Assistant**, AI Research & Development, National Formosa University · Feb 2025 – present
