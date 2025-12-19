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

Started by user RAVINDRA M.O

Obtained Jenkinsfile from git https://github.com/RavindraM0/cicd-project.git
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins
 in /var/lib/jenkins/workspace/cicd-project
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Declarative: Checkout SCM)
[Pipeline] checkout
Selected Git installation does not exist. Using Default
The recommended git tool is: NONE
No credentials specified
Cloning the remote Git repository
Cloning repository https://github.com/RavindraM0/cicd-project.git
 > git init /var/lib/jenkins/workspace/cicd-project # timeout=10
Fetching upstream changes from https://github.com/RavindraM0/cicd-project.git
 > git --version # timeout=10
 > git --version # 'git version 2.34.1'
 > git fetch --tags --force --progress -- https://github.com/RavindraM0/cicd-project.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git config remote.origin.url https://github.com/RavindraM0/cicd-project.git # timeout=10
 > git config --add remote.origin.fetch +refs/heads/*:refs/remotes/origin/* # timeout=10
Avoid second fetch
 > git rev-parse origin/main^{commit} # timeout=10
Checking out Revision fedc323f61375bcf41e8c9a073eedbfff304cac0 (origin/main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f fedc323f61375bcf41e8c9a073eedbfff304cac0 # timeout=10
Commit message: "Initial CI/CD project"
First time build. Skipping changelog.
[Pipeline] }
[Pipeline] // stage
[Pipeline] withEnv
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Build Docker Image)
[Pipeline] sh
+ docker build -t cicd-project .
#0 building with "default" instance using docker driver

#1 [internal] load build definition from Dockerfile
#1 transferring dockerfile:
#1 transferring dockerfile: 184B 0.1s done
#1 DONE 0.6s

#2 [internal] load metadata for docker.io/library/python:3.9-slim
#2 DONE 11.6s

#3 [internal] load .dockerignore
#3 transferring context:
#3 transferring context: 2B 0.0s done
#3 DONE 0.1s

#4 [internal] load build context
#4 transferring context: 246B 0.0s done
#4 DONE 0.2s

#5 [1/5] FROM docker.io/library/python:3.9-slim@sha256:2d97f6910b16bd338d3060f261f53f144965f755599aab1acda1e13cf1731b1b
#5 resolve docker.io/library/python:3.9-slim@sha256:2d97f6910b16bd338d3060f261f53f144965f755599aab1acda1e13cf1731b1b 0.3s done
#5 DONE 0.3s

#6 [2/5] WORKDIR /app
#6 CACHED

#7 [3/5] COPY requirements.txt .
#7 CACHED

#8 [4/5] RUN pip install -r requirements.txt
#8 CACHED

#9 [5/5] COPY app.py .
#9 CACHED

#10 exporting to image
#10 exporting layers 0.0s done
#10 exporting manifest sha256:d231a57d9d820aac41c0dd72925ceafedc0d06a6c2ff31693f3bffdee433fd71 0.1s done
#10 exporting config sha256:81ca4ac3d02d51a0d434cabf8e235e26410185f8ccf8d922a0e02a87821c46ab 0.1s done
#10 exporting attestation manifest sha256:02b4786e86c03cdc890aad4164be1ed09ad025d1c6d55d3641025e2fe394f87e
#10 exporting attestation manifest sha256:02b4786e86c03cdc890aad4164be1ed09ad025d1c6d55d3641025e2fe394f87e 0.2s done
#10 exporting manifest list sha256:6843931169a5e22192096a0bf981df9a1955cdf3da1e96e21ae91cde269b5683
#10 exporting manifest list sha256:6843931169a5e22192096a0bf981df9a1955cdf3da1e96e21ae91cde269b5683 0.1s done
#10 naming to docker.io/library/cicd-project:latest 0.1s done
#10 unpacking to docker.io/library/cicd-project:latest 0.1s done
#10 DONE 1.4s
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Run Docker Container)
[Pipeline] sh
+ docker stop cicd
Error response from daemon: No such container: cicd
+ true
+ docker rm cicd
Error response from daemon: No such container: cicd
+ true
+ docker run -d -p 5000:5000 --name cicd cicd-project
66019d951f85dbfc7f0b71af49e92efb4b65ad549fb0b863ee8e321fab103944
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // withEnv
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS


