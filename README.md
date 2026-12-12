# AI_mock_interview
An AI-powered mock interview platform that analyzes resumes, generates personalized questions, evaluates candidate responses, and provides performance reports. It includes AI-based proctoring using camera and microphone inputs to detect suspicious activities, track violations, and maintain interview integrity.

# AI-Powered Mock Interview Platform

## Overview
An AI-powered mock interview platform that analyzes candidate resumes, generates personalized interview questions, evaluates answers, and provides performance reports. It also includes an AI-based proctoring system to monitor interview sessions and maintain interview integrity.

## Features
- **Resume Analysis:** Extracts skills, projects, education, and experience from uploaded resumes.
- **Personalized Questions:** Generates questions based on the candidate's resume.
- **Adaptive Difficulty:** Adjusts question difficulty across five levels based on candidate performance.
- **Answer Evaluation:** Evaluates answers using NLP, semantic similarity, and scoring techniques.
- **AI Integration:** Uses Claude API for optional question generation, answer grading, and feedback.
- **Voice Interaction:** Supports speech-to-text and text-to-speech.
- **AI Proctoring:** Detects tab switching, window changes, fullscreen exits, multiple faces, candidate absence, and looking away.
- **Violation Tracking:** Records suspicious activities and ends the interview after three violations by default.
- **Performance Report:** Provides overall scores, skill-wise feedback, and proctoring details.

## Tech Stack
- **Backend:** Python, FastAPI
- **Frontend:** HTML, CSS, JavaScript
- **Machine Learning:** Scikit-learn, TF-IDF
- **Deep Learning:** Sentence Transformers, TensorFlow.js, BlazeFace
- **LLM:** Anthropic Claude API
- **Speech:** Web Speech API
- **Resume Processing:** PDFPlumber, python-docx

## Team Members & Contributions

This project was developed collaboratively by a team of five members.

1. **Surya (Member 1):** Resume Parsing and Candidate Profile Creation.
2. **Surekha (Member 2):** Question Generation and Adaptive Difficulty.
3. **Sruthi (Member 3):** Answer Evaluation and Performance Reporting.
4. **Kalyani (Member 4):** AI Proctoring and Malpractice Detection.
5. **Abdul Kushiya (Member 5):** Frontend Integration and Speech Interaction.

## My Contribution
Developed the AI Proctoring module, including camera-based face monitoring, suspicious activity detection, violation tracking, and interview termination after the configured violation limit.

## Installation & Setup

**Prerequisites:** Python 3.10+, Chrome or Edge, webcam, and microphone.

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   cd ai-mock-interview
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:
   ```bash
   .venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create your environment file:

   ```bash
   copy .env.example .env
   ```

   Add your Anthropic API key to `.env` if you want to enable Claude-powered features. It is optional.

5. Start the application:

   ```bash
   uvicorn backend.app:app --reload
   ```

6. Open your browser and visit:

   `http://localhost:8000`

## Running Tests

```bash
python -m pytest tests
```

## Project Structure

```text
ai-mock-interview/
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── resume_parser.py
│   ├── knowledge.py
│   ├── question_engine.py
│   ├── difficulty.py
│   ├── evaluator.py
│   ├── session.py
│   └── llm.py
├── frontend/
│   ├── index.html
│   ├── css/
│   └── js/
│       ├── app.js
│       ├── proctor.js
│       └── speech.js
├── tests/
├── sample/
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Note
The application can run without an Anthropic API key using its built-in question generation and ML-based evaluation pipeline. Interview sessions are currently stored in memory and are cleared when the server restarts.
