# 🚀 CI/CD Pipeline using GitHub, Jenkins & Docker

## 📌 Project Description
This project demonstrates a **fully functional CI/CD pipeline** built using **GitHub, Jenkins, and Docker**.  
The pipeline automates the process of **code checkout, Docker image build, and container deployment** on a Linux (WSL Ubuntu) environment.

The application is deployed as a Docker container and is accessible via **localhost:5000**.

---

## 🧰 Tech Stack
- 🐙 GitHub – Source Code Repository
- 🤖 Jenkins – CI/CD Automation
- 🐳 Docker – Containerization
- 🐍 Python – Application Language
- 🐧 Ubuntu (WSL) – Execution Environment

---

## 🔄 CI/CD Pipeline Architecture

┌────────────┐        ┌────────────┐        ┌──────────────┐        ┌──────────────┐
│  🐙 GitHub  │ ───▶   │ 🤖 Jenkins  │ ───▶   │ 🐳 Docker     │ ───▶   │ 🌐 Application │
│  Repository│        │  Pipeline  │        │  Container   │        │  (Port 5000) │
└────────────┘        └────────────┘        └──────────────┘        └──────────────┘

Running on Jenkins
in /var/lib/jenkins/workspace/cicd-project


---

## ⚙️ Jenkins Pipeline Workflow

### 1️⃣ Checkout Source Code
- Jenkins pulls the latest code from GitHub
- Jenkinsfile is fetched from the repository root
- Workspace location:


---

### 2️⃣ Build Docker Image
- Jenkins builds a Docker image using the Dockerfile
- Base image: `python:3.9-slim`
- Installs dependencies from `requirements.txt`


docker build -t cicd-project .
docker stop cicd || true
docker rm cicd || true
docker run -d -p 5000:5000 --name cicd cicd-project
http://localhost:5000

cicd-project/
│
├── app.py              # Python application
├── requirements.txt    # Application dependencies
├── Dockerfile          # Docker build instructions
├── Jenkinsfile         # CI/CD pipeline definition
└── README.md           # Project documentation


