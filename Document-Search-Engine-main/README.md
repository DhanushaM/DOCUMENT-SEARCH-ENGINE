
# 🔍 DocSearch AI – Document Search Engine

DocSearch AI is a full-stack AI-powered semantic document search engine developed as part of an AI & Cloud Computing Internship Project (2025–2026).
It enables users to search documents using natural language queries, leveraging vector embeddings and semantic similarity instead of traditional keyword matching.

---

## 🚀 Features

* 🔎 Semantic Search Engine** – Understands meaning, not just keywords
* 📂 Multi-format Document Support** – PDF, DOCX, TXT, PPT
* 🧠 AI-Powered Insights Panel – Displays similarity scores & model info
* 🕒 Recent Search History – Tracks previously searched queries
* 📊 System Analytics Dashboard
* 📤 Drag-and-Drop Document Upload
* 🌐 Cloud Deployment Ready (Docker + AWS)

---

## 🏗️ Project Architecture

The project follows a **full-stack architecture**:

### 🔹 Backend (Python Flask)

* REST API built using Flask
* Handles document indexing & semantic search
* Uses embeddings for similarity computation
* CORS enabled for frontend integration

### 🔹 Frontend (React.js)

* Interactive UI for search and document management
* Sidebar navigation (Search, Documents, Collections, Analytics)
* Real-time search interface with filters

### 🔹 Cloud & DevOps

* Dockerized services using Docker Compose
* AWS deployment configuration included
* Environment variables for API keys

---

## 📁 Project Structure

```
Document-Search-Engine/
│── backend/
│   ├── app_backend.py
│   ├── requirements.txt
│
│── frontend/
│   ├── App_frontend.jsx
│
│── deployment/
│   ├── cloud_deploy_guide.sh
│
│── document_search_engine_app.html
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git https://github.com/DhanushaM/DOCUMENT-SEARCH-ENGINE
```

### 2️⃣ Backend Setup (Flask)

```bash
pip install -r requirements.txt
python app_backend.py
```

Backend runs at:

```
http://127.0.0.1:5000
```

### 3️⃣ Frontend Setup (React)

```bash
npm install
npm start
```

Frontend runs at:

```
http://localhost:3000
```

---

## 🐳 Docker Deployment

Run the full application using Docker:

```bash
docker-compose up --build
```

---

## ☁️ Environment Variables

Create a `.env` file or export variables:

```
OPENAI_API_KEY=your_openai_key
PINECONE_API_KEY=your_pinecone_key
```

---

## 📊 System Overview

* 📄 Documents Indexed: 4,800+
* 📐 Vector Dimensions: 1536
* ⚡ Avg Latency: ~42ms
* 🤖 Model: ada-v3

---

## 💡 Usage

* Enter queries like:

  * *"How does gradient descent work?"*
  * *"Explain cloud architecture patterns"*
* Apply filters by:

  * Document type (PDF, DOCX, etc.)
  * Year
* Upload new documents using drag-and-drop

---

## 🧪 Technologies Used

* Backend: Python, Flask, NumPy
* Frontend: React.js
* AI/ML: Embeddings & Semantic Search
* Cloud: AWS, Docker
* Tools: VS Code, Git

---

## 📸 Screenshots Included

* GitHub Repository Overview
* Backend Code (VS Code)
* Live Application UI
* Cloud Deployment Configuration

---

## 📌 Best Practices Followed

* ✅ Modular code structure (Frontend & Backend separation)
* ✅ PEP 8 compliant Python code
* ✅ Version control using Git
* ✅ Containerized deployment
* ✅ Clean UI/UX design

---

## 👩‍💻 Author

DHANUSHA M
GitHub: https://github.com/DhanushaM

---

## 📜 License

This project is developed for academic and internship purposes.
Feel free to use and modify for learning.

---

## ⭐ Acknowledgment

This project was developed as part of an AI & Cloud Computing Internship Program, demonstrating real-world application of:

* Semantic Search
* Cloud Deployment
* Full Stack Development

---

⭐ *If you found this project useful, consider giving it a star!*
