# AI Medical Image Analysis Platform

**Research & Educational Use Only — Not for Clinical Diagnosis**

A full-stack platform for analyzing chest X-ray (and similar) medical images using a pretrained DenseNet-121 model. Users can upload images, receive multi-label pathology predictions with confidence scores, Grad-CAM visual explanations, and plain-language reports. Case history tracking is included for longitudinal review.

## Features

- **Image upload**: PNG, JPEG, DICOM (.dcm), TIFF, BMP
- **Preprocessing & normalization** for the model
- **Multi-label classification** of 18 thoracic findings (torchxrayvision DenseNet121 trained on NIH, CheXpert, MIMIC-CXR, PadChest, etc.)
- **Grad-CAM heatmaps** highlighting regions that influenced the top predictions
- **Plain-language report** with confidence scores and strong clinical disclaimer
- **Case history view** — track multiple scans over time by patient/case ID
- **Modern dark UI** (React + Vite)

## Tech Stack

| Layer      | Technology                                      |
|------------|-------------------------------------------------|
| Model      | PyTorch, torchxrayvision (DenseNet-121)         |
| Explainability | pytorch-grad-cam (Grad-CAM)                  |
| Backend    | FastAPI, Uvicorn, pydicom, OpenCV, Pillow       |
| Frontend   | React 19, Vite                                  |
| Storage    | Local filesystem (uploads + JSON history)       |

## Quick Start

### 1. Backend

```bash
cd backend
# Ensure dependencies (example):
# pip install torch torchvision torchxrayvision grad-cam fastapi uvicorn python-multipart pydicom opencv-python-headless pillow numpy
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

API docs: http://localhost:8000/docs

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 (proxied to backend).

### 3. Sample images

Synthetic chest X-ray style images are in `samples/`. You can also use any public-domain chest radiograph (e.g. from NIH ChestX-ray14 samples or Wikimedia Commons public-domain medical images).

## API Endpoints

- `GET  /api/health` — health check
- `GET  /api/pathologies` — list of model findings + descriptions
- `POST /api/analyze` — upload image + optional patient_id / notes / threshold → findings + heatmaps + report
- `GET  /api/history` — list past cases (optional `?patient_id=`)
- `GET  /api/history/{case_id}` — full case detail
- `DELETE /api/history/{case_id}` — remove a case

## Disclaimer

This software is intended **solely for research, teaching, and educational demonstration**.  
It is **not** a medical device, **not** FDA/CE cleared, and **must not** be used for clinical diagnosis or treatment decisions. Always consult qualified healthcare professionals.

## Model Notes

- Model: `torchxrayvision.models.DenseNet(weights="densenet121-res224-all")`
- 18 output labels (Atelectasis, Consolidation, Infiltration, Pneumothorax, Edema, Emphysema, Fibrosis, Effusion, Pneumonia, Pleural Thickening, Cardiomegaly, Nodule, Mass, Hernia, Lung Lesion, Fracture, Lung Opacity, Enlarged Cardiomediastinum)
- Input: single-channel 224×224, library-specific normalization
- Grad-CAM target layer: `features.denseblock4`

## License / Attribution

- torchxrayvision and its pretrained weights: see upstream licenses
- Platform code: provided for educational use
