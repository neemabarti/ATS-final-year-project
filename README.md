# 🚀 Smart Application Tracking System (AI-Based)

### Skill Gap Analysis & Explainable Candidate Ranking

---

## 📌 Overview

This project is an **AI-powered Applicant Tracking System (ATS)** designed to overcome the limitations of traditional recruitment tools.

Unlike conventional ATS platforms that rely on keyword matching, this system uses **semantic understanding, explainable scoring, and skill gap analysis** to evaluate candidates more effectively and transparently.

---

## 🎯 Problem

Most existing ATS tools:

* Rely on keyword-based filtering
* Provide non-transparent rankings
* Do not guide candidates on how to improve

---

## 💡 Solution

This system introduces:

* **Semantic resume-job matching (NLP-based)**
* **Explainable candidate scoring**
* **Skill gap identification with recommendations**

---

## 🔥 Features

* 📄 Resume Upload & Parsing
* 🧠 Semantic Matching (NLP, not keyword-based)
* 📊 Multi-factor Scoring System
* 🔍 Explainable Ranking (score breakdown)
* 📉 Skill Gap Detection
* 📈 Personalized Recommendations
* 🏆 Candidate Ranking Dashboard

---

## 🏗️ Tech Stack

### Frontend

* React.js

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### AI / NLP

* Sentence-BERT (semantic similarity)
* scikit-learn (scoring model)

---

## 📂 Project Structure

```bash
smart-ats/
│
├── client/              # React Frontend
│   ├── src/
│   └── public/
│
├── server/              # Node.js Backend
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── uploads/
│
├── ai-service/          # Python AI/NLP service
│   ├── model/
│   ├── utils/
│   └── app.py
│
├── README.md
└── package.json
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/smart-ats.git
cd smart-ats
```

---

### 2. Install Dependencies

#### Frontend

```bash
cd client
npm install
```

#### Backend

```bash
cd ../server
npm install
```

#### AI Service (Python)

```bash
cd ../ai-service
pip install -r requirements.txt
```

---

## ▶️ Running the Project

### Start Backend

```bash
cd server
npm start
```

### Start Frontend

```bash
cd client
npm start
```

### Start AI Service

```bash
cd ai-service
python app.py
```

---

## 🔄 Workflow

```text
Upload Resume
     ↓
Extract Text
     ↓
Semantic Analysis (NLP)
     ↓
Score Calculation
     ↓
Skill Gap Detection
     ↓
Ranking
     ↓
Explainable Output
```

---

## 📊 Example Output

```json
{
  "candidate": "Neema",
  "score": 82,
  "similarity": 0.78,
  "gaps": ["Docker"],
  "explanation": {
    "skills": 40,
    "experience": 25,
    "projects": 17
  }
}
```

---

## 🚧 Current Status

* Basic project structure setup
* Resume upload implemented
* NLP integration in progress
* Scoring & ranking logic under development

---

## 🔮 Future Improvements

* Advanced NLP models
* Better recommendation engine
* Bias reduction system
* Real-time job integration

---

## 🎯 Objective

To build an **AI-based, transparent, and candidate-centric recruitment system** that:

* Improves hiring decisions
* Reduces bias
* Helps candidates grow

---

## 👩‍💻 Author

Neema Barti

---

## ⭐ Contribution

Pull requests are welcome. For major changes, please open an issue first.

---

## 📜 License

For educational and academic use only.
