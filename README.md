# 🎙️ Local AI Transcript

An AI-powered speech transcription application that records audio directly from the browser, converts speech to text using Whisper, and refines the transcript using a locally hosted Large Language Model (LLM). The application provides an entirely local workflow, ensuring privacy while delivering high-quality transcripts.

---

## Features

- 🎤 Browser-based audio recording
- 📝 Automatic speech-to-text transcription using Whisper
- 🤖 AI-powered transcript refinement and grammar correction
- 🔒 Fully local processing for enhanced privacy
- 📋 One-click copy to clipboard
- ⚡ Fast and responsive user interface
- 🌐 REST API powered by FastAPI

---

## Tech Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS

### Backend

- FastAPI
- Python
- Whisper (Speech Recognition)
- OpenAI-compatible LLM API
- Uvicorn

### AI Models

- Whisper
- Ollama / LM Studio / OpenAI-compatible APIs

---

## Project Structure

```
local-ai-transcript-app/
│
├── backend/
│   ├── app.py
│   ├── transcription.py
│   ├── system_prompt.txt
│   ├── pyproject.toml
│   └── .env
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd local-ai-transcript-app
```

---

## Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

or if using **uv**

```bash
uv sync
```

Start the backend server:

```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

---

## Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

The frontend will be available at

```
http://localhost:3000
```

---

## Environment Variables

Create a `.env` file inside the **backend** folder.

Example:

```env
LLM_BASE_URL=http://localhost:11434/v1
LLM_API_KEY=local
LLM_MODEL=llama3.1:8b
```

---

## API Endpoints

### POST `/api/transcribe`

Uploads recorded audio and returns the generated transcript.

---

### GET `/api/system-prompt`

Returns the active prompt used for transcript refinement.

---

## Workflow

```
User Records Audio
        │
        ▼
Frontend Uploads Audio
        │
        ▼
Whisper Speech-to-Text
        │
        ▼
LLM Transcript Refinement
        │
        ▼
Clean Transcript Returned
        │
        ▼
Display & Copy
```

---

## Future Enhancements

- Multi-language transcription
- Real-time streaming transcription
- Speaker diarization
- Translation support
- PDF and DOCX export
- Meeting summarization
- Keyword extraction
- AI-generated action items
- GPU acceleration
- User authentication
- Transcript history

---

## Skills Demonstrated

- FastAPI
- React
- TypeScript
- Python
- REST API Development
- Speech Recognition
- Prompt Engineering
- Large Language Models
- AI Application Development
- Local AI Deployment

---

## License

This project is intended for educational and portfolio purposes.
