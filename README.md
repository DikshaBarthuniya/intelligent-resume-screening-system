# Intelligent Resume Screening & Job Matching System

An NLP-based backend system that automates resume analysis, matches candidates with job descriptions, and generates structured ranking scores.

---

## 🚀 Overview

This project is designed to simulate a real-world hiring workflow where resumes are automatically analyzed and ranked against job descriptions using Natural Language Processing techniques.

The system extracts relevant skills, computes similarity scores, and provides intelligent candidate evaluation metrics.

---

## 🧠 Key Features

- Resume text extraction (PDF parsing)
- Job description analysis
- Skill extraction using NLP
- Resume-to-job similarity scoring
- Candidate ranking system
- REST API endpoints for scalable integration
- Structured scoring logic for recruiter insights

---

## 🏗️ Tech Stack

- **Python**
- **FastAPI**
- **spaCy / scikit-learn (NLP)**
- **Pandas**
- **SQLite / PostgreSQL**
- **Uvicorn (ASGI Server)**

---

## 📂 Project Architecture

intelligent-resume-screening-system/
│
├── app/
│ ├── main.py
│ ├── resume_parser.py
│ ├── job_matcher.py
│ ├── scoring_engine.py
│ └── models.py
│
├── data/
│ ├── sample_resumes/
│ └── job_descriptions/
│
├── requirements.txt
└── README.md


---

## ⚙️ Core Workflow

1. Upload Resume (PDF)
2. Extract and preprocess text
3. Extract relevant skills using NLP
4. Compare with job description
5. Generate match percentage
6. Rank candidates based on scoring logic

---

## 📊 Sample API Endpoints

| Method | Endpoint | Description |
|--------|----------|------------|
| POST   | /upload-resume | Upload candidate resume |
| POST   | /match-job | Match resume with job description |
| GET    | /rank-candidates | Retrieve ranked candidate list |

---

## 🎯 Use Case

Designed to help HR teams and recruitment platforms automate initial candidate screening and improve hiring efficiency using intelligent scoring mechanisms.

---

## 🔮 Future Enhancements

- ML-based candidate success prediction
- Dashboard for recruiter analytics
- Cloud deployment (AWS / Azure)
- Role-based authentication system

---

## 📌 Status

🚧 Under Development – Enhancing NLP accuracy and scoring optimization.

---

## 👩‍💻 Author

Diksha Barthuniya  
Backend Developer | ML Enthusiast
