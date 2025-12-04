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
