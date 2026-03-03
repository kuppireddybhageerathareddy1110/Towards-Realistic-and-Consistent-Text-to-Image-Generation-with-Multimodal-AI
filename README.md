
# Towards Realistic and Consistent Text-to-Image Generation with Multimodal AI

> **Capstone Project – B.Tech Computer Science and Engineering**  
> **VIT-AP University | December 2025**
> 
> **https://onedrive.live.com/?id=928F789C61665B0E%21sf4a38d9e9cb9458ba8fbc5cc2542e0b8&cid=928F789C61665B0E&redeem=aHR0cHM6Ly8xZHJ2Lm1zL2YvYy85MjhmNzg5YzYxNjY1YjBlL0VvaElnSmpTVDhGRGljdUktX2JPMF9VQmZRZnl3QS1UWktSYi1BUC1SQ3FxS3c**
This repository presents a **multimodal diffusion-based framework** for generating **realistic, identity-consistent text-to-image outputs** across **multiple viewpoints, actions, and narrative scenes**.  
The work focuses on solving one of the core limitations of modern diffusion models: **maintaining character consistency across multiple generated images**.

---

## 📌 Project Highlights

- ✅ Identity-consistent character generation (front / left / right / back views)
- ✅ Multi-scene storytelling with stable visual identity
- ✅ Action and pose consistency across dynamic scenes
- ✅ Hybrid **SDXL + ControlNet** architecture
- ✅ Quantitative evaluation using **CLIPScore, LPIPS, PSNR, SSIM, DINO**
- ✅ Fully reproducible pipelines using open-source tools

---

## 🧠 Problem Statement

While diffusion-based models such as **Stable Diffusion XL (SDXL)** generate visually impressive images, they struggle with:

- Character identity drift across images
- Inconsistent poses, clothing, and structure
- Weak continuity in storytelling and multi-view generation

This project proposes a **reference-guided multimodal pipeline** that integrates **structural conditioning and semantic alignment** to solve these issues.

---

## 🏗️ System Architecture Overview

The solution is built around **three coordinated pipelines**:

### 🔹 Pipeline 1: SDXL + ControlNet Storytelling
- Generates **multi-scene narratives**
- Maintains character consistency across environments
- Uses **Canny edge conditioning** for structural control

### 🔹 Pipeline 2: Hybrid SDXL + ControlNet (Actions & Poses)
- Generates **dynamic actions and pose variations**
- Ensures stable identity under motion
- Supports fallback via Hugging Face Inference API

### 🔹 Pipeline 3: Multi-View Character Generation
- Produces **front, back, left, right turnarounds**
- Supports **multi-scene story visualization**
- Focuses on identity preservation across viewpoints

---

## 🧪 Evaluation Metrics

The generated outputs are evaluated using:

| Metric     | Purpose |
|-----------|--------|
| **CLIPScore** | Text–image semantic alignment |
| **LPIPS** | Perceptual similarity |
| **DINO Similarity** | Identity consistency |
| **PSNR** | Pixel-level fidelity |
| **SSIM** | Structural similarity |
| **FID** | Distribution realism |

Results demonstrate **significant improvements** over baseline SDXL generation.

---

## 📁 Repository Structure

```

.
├── codes/
│   ├── image generation/
│   ├── pipeline-1/
│   ├── pipeline-2/
│   ├── pipeline-3/
│   └── pipeline-4/
│
├── final-report/
│   ├── capstone-final-report.pdf
│   ├── final-doc.tex
│   └── images/
│
├── final_documents/
│   ├── review_paper.pdf
│   ├── survey-paper.tex
│   └── survey-text2image.pdf
│
├── research papers/
│   └── (2017–2025 diffusion & T2I literature)
│
├── xml/
│   └── SDXL & ControlNet architecture diagrams
│
├── PPT/
│   └── Capstone presentation
│
└── README.md

````

---

## ⚙️ Technologies Used

- **Python 3.10+**
- **PyTorch**
- **Hugging Face Diffusers**
- **Stable Diffusion XL (SDXL)**
- **ControlNet (Canny)**
- **CLIP**
- **OpenCV**
- **NumPy, SciPy**
- **Google Colab / CUDA GPUs**

---

## 🚀 How to Run (Quick Start)

### 1️⃣ Install Dependencies
```bash
pip install diffusers transformers accelerate safetensors \
torch torchvision torchaudio controlnet_aux opencv-python
````

### 2️⃣ Run Pipelines

* Open the required notebook from:

  ```
  codes/pipeline-1/
  codes/pipeline-2/
  codes/pipeline-3/
  ```
* Execute cells sequentially (GPU recommended)

### 3️⃣ Generate Outputs

* Turnarounds
* Action poses
* Story scenes
  Saved automatically in output directories.

---

## 📊 Key Results Summary

* CLIP similarity: **0.85 – 0.92**
* DINO identity similarity: **up to 0.93**
* Stable SSIM and PSNR across scenes
* Strong narrative and structural coherence

---

## 📈 Cost Analysis

| Category                 | Cost   |
| ------------------------ | ------ |
| Software                 | ₹0     |
| Models                   | ₹0     |
| Google Colab (Free Tier) | ₹0     |
| Hugging Face API         | ₹0     |
| **Total Cost**           | **₹0** |

(Optional Colab Pro+: ~₹2,000/month)

---

## 🔮 Future Work

* 3D-aware diffusion (EG3D, Zero123++, NeRF)
* Video diffusion and temporal consistency
* DreamBooth / LoRA personalization
* Interactive UI for creators
* Multi-character story generation

---

## 👨‍🎓 Authors

* **Kuppireddy Bhageeratha Reddy** (22BCE20355)


## 📜 License

This project is intended for **academic and research purposes**.
All referenced models and tools follow their respective open-source licenses.

---

## ⭐ Acknowledgements

We acknowledge the open-source community and contributors to:

* PyTorch
* Hugging Face
* Stable Diffusion
* ControlNet


---

**If you find this repository useful, please ⭐ star it.**


