# 🛰️ From Orbit to Actionable Intelligence — Earth Observation & GeoAI Portfolio

An interactive, projection-ready **Streamlit** portfolio dashboard prepared by **Dr. Muzaffer Can Iban** for the technical interview with **Planetek Italia** (Bari, Italy — 30 November 2026).

The application presents five end-to-end Earth Observation (EO) and GeoAI research modules—bridging physical remote sensing rigor, leakage-free validation, and cloud-native foundation model embeddings for operational EO services.

---

## 🧭 Portfolio Modules

| Module | Focus Area | Key Highlights & Results |
| :--- | :--- | :--- |
| **1 · VHR Damage & Building Maps** | Post-Earthquake Rapid Mapping & National Segmentation Benchmark | • **Two-Stage Scene Triage (Maxar VHR):** ResNet-101 urban filter ($99.17\%$ acc.) + DenseNet-121 collapse detection ($93.33\%$ acc.) across Antakya & Iskenderun.<br>• **Building Localization:** YOLOv7 achieved $0.79\text{ mAP@.5}$ (216 collapsed structures across $28.20\text{ km}^2$).<br>• **GeoAI-RESPOND Dataset:** 18,656 tiles ($142\text{ km}^2$, $0.35\text{ m}$ GSD) with a $\ge 150\text{ m}$ physical anti-leakage buffer; Mask2Former-SwinS reached $85.89\%$ Building IoU. |
| **2 · 360° Urban Asset Maps** | Street-Level Auxiliary Ground-Truthing & Urban Digital Twins | • **PalmCity Dataset:** 5,232 geo-tagged GoPro Max 360 panoramas across Mersin, Türkiye (830 labeled across 32 semantic classes & 5 Mediterranean urban typologies).<br>• **20-Model Benchmark:** Mask2Former-SwinS led at $0.4915\text{ mIoU}$ (Sky $0.99$, Road $0.94$, Building $0.93$, Tree $0.83$); STDC2 led real-time models ($0.4435\text{ mIoU}$).<br>• Anchors orbital LST / Urban Heat Island analytics in street-level reality. |
| **3 · SAR Wheat Height Analytics** | All-Weather Multi-Band SAR Agronomy | • **Sensor Ablations:** Sentinel-1 (C-band), PAZ / TerraSAR-X (X-band), and combined C+X fusion across 36 model runs (RF, XGBoost, LightGBM).<br>• **Lightweight Feature Selection:** Pruned 39 radar predictors down to 5–14 core physical drivers (e.g., IDPDD, dual-pol ratios, X-band coherence) using LASSO, Mutual Information, and SHAP-RFE.<br>• Automatically renders Top-12 held-out $R^2$ benchmarks from `latest_model_metrics.csv`. |
| **4 · PolSAR & FM Rice Mapping** | Cross-Border Crop Monitoring with RADARSAT-2 & Foundation Models | • **Cross-Border Ground Truth:** Spatially separated validation across Saedinenie (Bulgaria) and Gönen (Türkiye).<br>• **Key Finding:** XGBoost on precomputed **AlphaEarth-64** embeddings achieved $92.37\%$ Rice IoU (and linear Logistic Regression reached $94.18\%\text{ mIoU}$), outperforming heavy Vision Foundation Models on single-date RADARSAT-2 ($86.24\%$ Rice IoU with SAM ViT-B on Freeman–Durden decomposition). |
| **5 · AlphaEarth & Planetek Fit** | EO Embeddings Architecture & Strategic Service Integration | • Plain-language breakdown of EO embeddings, foundation models vs. precomputed embedding products, and the global EO ecosystem (SSL4EO-S12, Prithvi-EO-2.0, SatMAE, CROMA, Clay, AlphaEarth).<br>• Storage efficiency (Int8 COGs $\approx 4\times$ smaller) and Model A/B/C hybrid evaluation framework.<br>• Strategic alignment with **Rheticus®**, **IRIDE Soil Sealing**, **Copernicus CLMS Coastal Zone**, sovereign object storage, and **Symbiotic AI (SAI4EO) + Vector Databases**. |

---

## ⚡ Key Engineering & Design Features

- **Performance-Aware Navigation:** Uses `st.segmented_control` to render only the active module at a time, ensuring instant tab switching during live presentations.
- **Cached Asset Loading:** Images and CSV metrics are cached via `@st.cache_data` to eliminate redundant disk I/O.
- **Projection-Ready White Theme:** High-contrast typography, pure white background (`#FFFFFF`), black chart axes/labels, and zero-overlap Plotly layouts tailored for conference room displays.

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/30Nov2026_Planetek.git
cd 30Nov2026_Planetek
```

### 2. Install Dependencies
```bash
python3 -m pip install streamlit plotly pandas pillow
```

### 3. Run the Dashboard
```bash
python3 -m streamlit run streamlit_app.py
```

When running in **GitHub Codespaces**, open the forwarded port `8501` via the **Ports** tab or the **"Open in Browser"** prompt.

---

## 📂 Repository Structure

```text
30Nov2026_Planetek/
├── streamlit_app.py                  # Main single-file Streamlit application
├── README.md                         # Project documentation
├── latest_model_metrics.csv          # Optional MLflow metrics export for Module 3 (SAR Wheat Height)
├── scenclass_0.png                   # Module 1: Study area splits
├── scenclass_1.png                   # Module 1: Test patch predictions
├── scenclass_3.png                   # Module 1: Antakya city-wide triage map
├── detect1.png                       # Module 1: YOLOv7 individual building detections
├── detect2.png                       # Module 1: Antakya collapsed building density heatmap
├── bina1.png ... bina4.png           # Module 1: GeoAI-RESPOND labeling, >=150 m buffer & overlays
├── palm1.png                         # Module 2: 360° SVI ground truth vs. predictions
├── wheat1_studyarea_samples.png      # Module 3: Study area & in-situ sampling coordinates
├── wheat1_fieldvisitphotos.png       # Module 3: Multi-date agronomic field visits
├── pirinc_bulgaristan.png            # Module 4: Saedinenie multi-modal inputs
├── pirinc_turkiye.png                # Module 4: Gönen multi-modal inputs
├── pirinc_predict_error_*.png        # Module 4: Site-wise predicted & error maps
├── alphaearth_field.jpg              # Module 5: Global 64-D embedding field graphic
└── alphaearth_gcs.jpg                # Module 5: Cloud-native GCS COG delivery graphic
```

---

## 👨‍🔬 Author

**Dr. Muzaffer Can Iban**  
Earth Observation, Remote Sensing & GeoAI Researcher  
Prepared for Planetek Italia — Bari, Italy (November 2026)