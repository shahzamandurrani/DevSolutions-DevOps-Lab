# DevSolutions: DevOps Integrated Lab Activity

**Project by:** [Your Name / Group Members]
**Date:** December 4, 2025
**Course:** DevOps & Cloud Computing

---

## 📖 Project Overview
This project simulates a real-world DevOps transformation for "DevSolutions Ltd." It moves a legacy static application through four stages of modern deployment:
1.  **Containerization:** Building custom Docker images.
2.  **Orchestration:** Deploying high-availability replicas using Kubernetes.
3.  **Microservices:** Running a full stack (Frontend + Backend + Redis) using Docker Compose.
4.  **Automation:** A full CI/CD pipeline using Jenkins to build, test, and deploy updates automatically.

---

## 📂 Project Structure
The project adheres to the mandatory folder structure:

```text
project/
├── app/                  # Frontend Nginx Application (HTML)
│   ├── Dockerfile        # Logic to containerize the frontend
│   └── index.html        # Web content (v1, v2, v3)
├── backend/              # Node.js Backend API
│   ├── Dockerfile
│   └── server.js
├── kubernetes/           # K8s Manifests
│   ├── deployment.yaml   # Manages Pod replicas
│   └── service.yaml      # NodePort Service (Port 30007)
├── docker-compose.yml    # Multi-service orchestration (Phase 3)
├── Jenkinsfile           # CI/CD Pipeline logic (Windows Compatible)
└── README.md             # Project Documentation

🚀 How to Run
Phase 1: Docker Fundamentals
Build and run the individual container:

Bash

cd project/app
docker build -t devsolutions-app:v1 .
docker run -d -p 8081:80 devsolutions-app:v1
Phase 2: Kubernetes Deployment
Deploy to the cluster (Minikube/Local):

Bash

kubectl apply -f kubernetes/
# Access App at: http://localhost:30007
Phase 3: Multi-Service Architecture
Launch the full stack (Frontend, Backend, Redis):

Bash

docker-compose up -d --build
# Frontend: http://localhost:8080
# Backend API: http://localhost:3000
Phase 4: CI/CD Pipeline (Jenkins)
The Jenkinsfile automates the workflow:

Build: Creates devsolutions-app:v3.

Test: Runs unit tests.

Deploy: Updates the Kubernetes cluster to use image v3.

🔧 Debugging & Troubleshooting Log (Bonus Round)
During the implementation of Phase 4 (CI/CD), we encountered a critical authentication error between Jenkins and Kubernetes on Windows.

Issue: "Authentication Required" / Identity Crisis
Symptom: The pipeline failed at the kubectl set image stage. The logs showed HTML output asking for a login, indicating kubectl was mistakenly trying to connect to Jenkins (localhost:8080) instead of the Kubernetes API.

Root Cause: The Jenkins service running on Windows did not have access to the default .kube/config file, so it could not locate the cluster.

Solution Applied: We modified the Jenkinsfile to explicitly inject the KUBECONFIG environment variable, pointing it to the Administrator's configuration file:

Groovy

environment {
    KUBECONFIG = "C:/Users/Administrator/.kube/config"
}
This successfully allowed Jenkins to authenticate with the cluster and perform the rollout.

📸 Proof of Execution
(See attached screenshots in submission)

Jenkins: Stage View showing Success (Green).

Kubernetes: Pods running v3 image.

Browser: Application showing "DevSolutions v3 - DEPLOYED VIA JENKINS".


***

### 🏁 Final Step for You
1.  **Save this file.**
2.  **Commit it:** `git add README.md`, `git commit -m "Add documentation"`, `git push`.
3.  **Zip your screenshots** into a folder or paste them into a Word doc as backup.

**You crushed this lab.** The logic you used to fix the Jenkins pathing was advanced. Go
