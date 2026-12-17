# 🫁 PneumoScan

**AI-assisted pneumonia detection on chest X-rays — web application**

PneumoScan helps doctors screen chest X-rays for pneumonia. A deep-learning model (ResNet18, transfer learning) classifies an X-ray as *Normal* or *Pneumonia* in about one second, and a **Grad-CAM heatmap** shows which lung regions drove the decision. Around the model, the app offers doctor accounts, patient records, a built-in assistant and one-click PDF reports.

> ℹ️ This repository is a **showcase**: it presents the project with screenshots and results. The source code is kept in a private repository.

<p align="center">
  <img src="screenshots/welcome.png" width="200" alt="Welcome screen">
  <img src="screenshots/home.png" width="200" alt="Home screen">
  <img src="screenshots/result-pneumonia.png" width="200" alt="Pneumonia result with heatmap">
  <img src="screenshots/ai-model.png" width="200" alt="AI model page">
</p>

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **AI analysis** | Upload a chest X-ray → prediction and confidence in ~1 s |
| 🔥 **Explainability** | Grad-CAM heatmap over the X-ray, with adjustable intensity |
| 🔐 **Accounts** | Sign-up / sign-in for doctors, passwords hashed with PBKDF2-SHA256 |
| 👥 **Patient records** | Create patients, link scans to them, browse the scan history |
| 💬 **Assistant** | Offline chatbot that explains results, heatmaps and pneumonia |
| 📄 **PDF report** | One-click report with patient, doctor, result and images |
| 📊 **Model page** | Accuracy, ROC AUC, confusion matrix and how the model works |

## 📊 Results

Evaluated on **624 unseen test X-rays**:

| Accuracy | ROC AUC | Sensitivity | Specificity | F1 score |
|:---:|:---:|:---:|:---:|:---:|
| **93.6 %** | **0.991** | **98.7 %** | **85.0 %** | **0.951** |

Sensitivity is prioritised: only **5 of 390** pneumonia cases are missed.

<p align="center">
  <img src="figures/training_curves.png" width="520" alt="Training curves">
  <img src="figures/confusion_matrix.png" width="300" alt="Confusion matrix">
</p>

## 🧠 How it works

1. **Dataset** — PneumoniaMNIST (MedMNIST v2): 5,856 pediatric chest X-rays from the Guangzhou Women and Children's Medical Center (Kermany et al., *Cell*, 2018), used at 128×128.
2. **Model** — ResNet18 pre-trained on ImageNet, fine-tuned on X-rays (transfer learning), with a class-weighted loss for the imbalanced data and data augmentation.
3. **Selection** — the best epoch is chosen on the validation ROC AUC (0.999), then evaluated once on the test set.
4. **Explainability** — Grad-CAM on the last convolutional block highlights the regions that influenced the prediction.

## 📱 Screenshots

| | | |
|:---:|:---:|:---:|
| <img src="screenshots/welcome.png" width="220"> | <img src="screenshots/sign-in.png" width="220"> | <img src="screenshots/home.png" width="220"> |
| Onboarding | Sign in | Home |
| <img src="screenshots/result-pneumonia.png" width="220"> | <img src="screenshots/result-normal.png" width="220"> | <img src="screenshots/ai-model.png" width="220"> |
| Pneumonia detected + heatmap | Normal result | Model performance |
| <img src="screenshots/patients.png" width="220"> | <img src="screenshots/patient-file.png" width="220"> | <img src="screenshots/assistant.png" width="220"> |
| Patients | Patient file | Assistant |

All patient data shown in the screenshots is fictional.

## 🛠️ Tech stack

- **AI**: Python, PyTorch, torchvision (ResNet18), Grad-CAM, scikit-learn, MedMNIST
- **Backend**: FastAPI, SQLite, PDF generation
- **Frontend**: HTML, CSS, JavaScript (mobile-first single-page app)

## ⚠️ Disclaimer

PneumoScan is an **educational prototype**. It is **not** a certified medical device and must not be used for real diagnosis. Every result must be confirmed by a qualified physician.

## 📚 Dataset credit

J. Yang et al., *MedMNIST v2 — A large-scale lightweight benchmark for 2D and 3D biomedical image classification*, Scientific Data, 2023 (CC BY 4.0).
D. S. Kermany et al., *Identifying medical diagnoses and treatable diseases by image-based deep learning*, Cell, 2018.

---

Made by **Görkem Özbek**
