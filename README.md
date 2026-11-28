# 📖 Ink Blaze — AI PDF Reader & MCQ Generator

A study-focused document reader for Android and iOS. Open a PDF or DOCX, highlight the parts that matter, and let a local LLM (via **Ollama**) turn your highlights into multiple-choice questions for self-testing.

![React Native](https://img.shields.io/badge/React_Native-Expo-20232A?logo=react)
![Flask](https://img.shields.io/badge/Flask-API-000000?logo=flask)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20(llama2)-black)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- 📂 Pick and open PDF / DOCX files on your phone
- 🖍️ Highlight text and save highlights per document
- 🤖 Generate MCQs from highlighted content with a local LLM (no API key, runs offline)
- 💬 Chat-style MCQ quiz interface
- 🎬 Onboarding screens with Lottie animations

## 🏗️ Architecture

```
React Native (Expo) app  ──HTTP──►  Flask API  ──►  PyMuPDF / python-docx (text extraction)
                                         └──────►  Ollama (llama2) → MCQ generation
```

| Endpoint | Method | Description |
|---|---|---|
| `/upload` | POST | Upload a file, returns extracted text |
| `/save-highlight` | POST | Save a highlight for a document |
| `/get-highlights` | GET | Fetch saved highlights |
| `/generate-mcq` | POST | Generate MCQs from text with Ollama |

## 📁 Project Structure

```
Pdf/
├── backend/
│   ├── app.py              # Flask API
│   └── requirements.txt
└── frontend/
    ├── app.js
    ├── components/         # PDFViewer, ReaderScreen, MCQChatbot, HighlightSaver…
    ├── services/           # File management
    └── utils/api.js        # Backend base URL
```

## 🚀 Getting Started

### 1. Local LLM
Install [Ollama](https://ollama.com) and pull the model:
```bash
ollama pull llama2
```

### 2. Backend
```bash
cd backend
pip install -r requirements.txt
python app.py          # http://localhost:5000
```

### 3. Mobile app
```bash
npm install
npx expo start
```
The Android emulator reaches the backend at `10.0.2.2:5000` (already set in `frontend/utils/api.js`). On a physical phone, change it to your computer's LAN IP.

> `react-native-pdf` needs a development build (`npx expo run:android`); it does not work in Expo Go.

## 🔮 Roadmap

- [ ] Swap llama2 for a smaller, faster model (e.g. `llama3.2:3b`)
- [ ] Export MCQs as a quiz deck
- [ ] Publish an APK on GitHub Releases

## 📄 License

[MIT](LICENSE)
