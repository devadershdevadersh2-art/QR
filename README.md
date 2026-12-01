# QUIShield AI: Explainable AI-Based Detection of QR Code Phishing (Quishing) in UPI Payment Systems

[![Research Paper](https://img.shields.io/badge/Paper-arXiv%3A2602.09015-burgundy?style=flat-square)](https://arxiv.org/abs/2602.09015)
[![Benchmark Dataset](https://img.shields.io/badge/Dataset-CIC--Trap4Phish%20(UNB)-blue?style=flat-square)](https://www.unb.ca/cic/datasets/trap4phish2025.html)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.15-EE4C2C?style=flat-square&logo=pytorch)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.165-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-R3F-black?style=flat-square&logo=threedotjs)](https://threejs.org/)
[![License](https://img.shields.io/badge/License-Academic%20Research-green?style=flat-square)]()

> **Tagline:** *"Scan Smart. Detect Threats. Protect Every Payment."*

**QUIShield AI** is a research-grade, multimodal artificial intelligence platform designed to detect **QR Code Phishing (Quishing)** and **Unified Payments Interface (UPI) payment fraud** before users proceed to malicious destinations or authorize deceptive debits.

---

## 📖 Research Foundations & Paper Citation

Based on the research paper:  
**"Explainable AI-Based Detection of QR Code Phishing (Quishing) in UPI Payment Systems: A Review and Evaluation Framework"**  
- **Preprint:** [arXiv:2602.09015](https://arxiv.org/abs/2602.09015)  
- **Benchmark Corpus:** [CIC-Trap4Phish (2025)](https://www.unb.ca/cic/datasets/trap4phish2025.html)  
  *Developed by researchers associated with the Canadian Institute for Cybersecurity (CIC), University of New Brunswick (UNB), Canada.*  
  *Corpus Metrics:* 1,005,000 QR images (430,000 benign, 575,000 malicious) and 1,048,574 URLs (433,918 benign, 614,656 malicious).

```bibtex
@article{quishield2026quishing,
  title={Explainable AI-Based Detection of QR Code Phishing (Quishing) in UPI Payment Systems: A Review and Evaluation Framework},
  author={Cybersecurity Research Group and Canadian Institute for Cybersecurity},
  journal={arXiv preprint arXiv:2602.09015},
  year={2026},
  url={https://arxiv.org/abs/2602.09015}
}
```

---

## 🛡️ Key System Architecture

```
   [ Uploaded QR Image / Camera Frame / Payload ]
                         │
        ┌────────────────┴────────────────┐
        ▼                                 ▼
┌──────────────────┐            ┌────────────────────┐
│ OpenCV Multi-    │            │ PyTorch CNN Vision │
│ Stage QR Decoder │            │   (QRQuishNet)     │
└────────┬─────────┘            └─────────┬──────────┘
         │ Decoded Payload                │ Optical P(Malicious)
         ├──────────────────┐             │
         ▼                  ▼             ▼
┌─────────────────┐ ┌───────────────┐ ┌──────────────┐
│  UPI Payment    │ │ 26 Lexical &  │ │ Grad-CAM     │
│ Protocol Audit  │ │ Structural    │ │ Saliency     │
│ (upi://pay)     │ │ Features      │ │ Attention    │
└────────┬────────┘ └───────┬───────┘ └──────┬───────┘
         │                  │                │
         │                  ▼                │
         │          ┌───────────────┐        │
         │          │ Tabular Suite │        │
         │          │ (XGBoost/RF)  │        │
         │          └───────┬───────┘        │
         │                  │                │
         │                  ├────────────────┘
         ▼                  ▼
┌────────────────────────────────────────────┐
│         Multimodal Fusion Engine           │
│   (Calibrated Late Fusion & Disagreement)  │
└─────────────────────┬──────────────────────┘
                      ▼
┌────────────────────────────────────────────┐
│  Decision: LOW RISK | SUSPICIOUS | HIGH    │
│  Explainable AI (SHAP + LIME Attribution)  │
│  Zero Auto-Execution Safety Guarantee      │
└────────────────────────────────────────────┘
```

---

## 🔒 Crucial Security Principles

1. **Zero Auto-Execution:** The scanner will **NEVER** automatically open a decoded URL or initiate a payment. The decoded destination is rendered purely as selectable text.
2. **Uncertainty is Never Safe:** If optical and URL detection branches exhibit disagreement or low calibrated confidence, the system defaults conservatively to `SUSPICIOUS` or `HIGH RISK`.
3. **No Credential Storage:** The system never requests or stores UPI PINs, OTPs, or net banking passwords.
4. **Merchant Verification Transparency:** The system explicitly marks unverified merchants as **UNVERIFIED** and will not claim merchant identity is verified without a trusted NPCI directory authority.

---

## 📊 Dataset Ingestion & Scientific Leakage Prevention

- **Deduplication:** Optical images are verified via MD5 hash comparison to eliminate duplicates; payload strings are deduplicated.
- **Grouped Domain Splitting:** Payloads sharing the same root FQDN or target domain are grouped together so that no related samples appear across both training and test partitions.
- **Isolated Synthetic UPI Dataset:** All UPI payment fraud demonstration vectors are stored separately (`datasets/synthetic_upi/`) and are **never** commingled with the CIC-Trap4Phish benchmark.

---

## 🚀 Quickstart & Installation

### Prerequisites
- Python 3.10+ (tested on Python 3.14)
- Node.js 18+ (tested on v24.22)
- npm or pnpm

### 1. Clone & Set Up Python Environment
```bash
# Clone the repository
git clone https://github.com/your-username/QUIShield-AI.git
cd QUIShield-AI

# Install Python ML dependencies
pip install -r requirements.txt
```

### 2. Set Up Frontend Environment
```bash
cd frontend
npm install --legacy-peer-deps
npm run build
cd ..
```

### 3. Run Backend API Server
```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```
*API Swagger Documentation is accessible at:* `http://127.0.0.1:8000/docs`

### 4. Run Frontend Development Server
In a separate terminal:
```bash
cd frontend
npm run dev
```
*Frontend opens at:* `http://localhost:5173`

---

## 🧪 Running Automated Tests

Execute the comprehensive test suites verifying feature extraction, UPI analysis, PyTorch inference, and live FastAPI endpoints:

```bash
# Run ML pipeline unit tests
python -m unittest tests/test_pipeline.py

# Run live backend API tests
python -m unittest tests/test_backend_live.py
```

---

## 📡 REST API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service health status and version. |
| `POST` | `/api/scan` | Upload QR image (PNG/JPG/WEBP); returns multimodal decision, Grad-CAM, SHAP, and UPI audit. |
| `POST` | `/api/decode` | Optical decoding only without risk classification. |
| `POST` | `/api/analyze` | Direct text evaluation of URL or UPI URI. |
| `POST` | `/api/train` | Triggers background training with epochs, batch size, and learning rate. |
| `POST` | `/api/train/stop` | Terminates active training gracefully. |
| `GET` | `/api/train/status` | Live training loss/accuracy curves and streaming logs. |
| `GET` | `/api/models` | Benchmark comparison metrics (Recall, Precision, F1, ROC-AUC, Latency). |
| `GET` | `/api/metrics` | ROC curves, PR curves, and confusion matrix data. |
| `GET` | `/api/dataset/stats` | Real dataset counts, split distributions, and image dimensions. |
| `GET` | `/api/dataset/upi-demo` | Synthetic Indian UPI demonstration vectors. |
| `POST` | `/api/dataset/import` | Ingest external directory containing benign/malicious QR images. |
| `GET` | `/api/history` | Historical prediction records from SQLite. |
| `DELETE` | `/api/history` | Clear stored prediction log. |

---

## 📑 Project Structure

```
QUIShield-AI/
├── backend/
│   ├── api/routes.py            # FastAPI API endpoints
│   ├── database/db.py           # SQLite persistence layer
│   ├── main.py                  # Server bootstrap & CORS
│   ├── schemas/payloads.py      # Pydantic validation schemas
│   ├── services/
│   │   ├── scanner_service.py   # Multimodal scan coordinator
│   │   ├── training_service.py  # Asynchronous training runner
│   │   └── upi_service.py       # UPI URI audit & heuristic engine
├── ml/
│   ├── checkpoints/             # Trained PyTorch and Joblib models
│   ├── data/
│   │   ├── dataset_manager.py   # CIC-Trap4Phish ingestion & deduplication
│   │   └── synthetic_upi_generator.py # Isolated UPI demonstration cases
│   ├── explainability/
│   │   └── xai_explainer.py     # SHAP, LIME, and natural language engine
│   ├── feature_extraction/
│   │   ├── qr_decoder.py        # OpenCV multi-stage adaptive decoder
│   │   └── url_features.py      # 26 structural and lexical extractors
│   ├── fusion/
│   │   └── multimodal_fusion.py # Calibrated late-fusion decision tree
│   ├── image_model/
│   │   ├── cnn.py               # PyTorch QRQuishNet architecture
│   │   └── gradcam.py           # Convolutional saliency attribution
│   └── url_model/
│       └── train_classifiers.py # Logistic Regression, Decision Tree, RF, XGBoost
├── frontend/
│   ├── src/
│   │   ├── components/          # Navbar, Footer, 3D Hero, Badges, Camera
│   │   ├── pages/               # 7 Dedicated Interactive Research Views
│   │   ├── services/api.ts      # Typed API client
│   │   └── types/index.ts       # TypeScript interface definitions
├── datasets/
│   ├── metadata/                # Dataset statistics and hashes
│   ├── processed/               # Extracted benign and malicious benchmark images
│   ├── splits/                  # Grouped train/val/test CSVs
│   └── synthetic_upi/           # Isolated UPI demonstration cases
├── reports/
│   └── evaluation/              # Model comparison JSON & Markdown report
├── tests/
│   ├── test_pipeline.py         # Unit tests for ML components
│   └── test_backend_live.py     # Integration tests for FastAPI endpoints
├── README.md
├── requirements.txt
├── package.json
└── .env.example
```

---

## ⚖️ License & Ethical Research Note

Developed for academic research and evaluation in payment cybersecurity. The CIC-Trap4Phish dataset is governed by the University of New Brunswick Canadian Institute for Cybersecurity academic license terms.
