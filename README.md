# 🚀 End-to-End ML Experiment Tracking System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-orange?style=for-the-badge&logo=mlflow)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

A production-ready implementation of an **ML Experiment Tracking System**. This project demonstrates how to track, compare, and report on machine learning experiments using **MLflow**, with flexible deployment options for both **Local Docker** and **Cloud/Managed** environments.

---

## 🎯 Key Features

*   **Experiment Tracking**: Logs parameters, metrics, and artifacts automatically.
*   **Hybrid Deployment**: Supports both **Docker (Self-Hosted)** and **Dagshub (Managed)** backends.
*   **Infrastructure as Code**: Fully containerized with `docker-compose`.
*   **Reporting Pipeline**: Automated PDF report generation from experiment data.

---

## 🧠 What it does

1.  **Trains** a Logistic Regression model on the Breast Cancer dataset.
2.  **Tracks** every run's accuracy, precision, and recall.
3.  **Compares** multiple runs to find the best model.
4.  **Generates** a PDF report (`experiment_report.pdf`) summarizing the results.

---

## 🚀 Quick Start (Choose your method)

### Option A: Cloud / Zero-Config (Dagshub) ☁️
*Easiest way to run without Docker.*

1.  Sign up for [Dagshub](https://dagshub.com) and create a repository.
2.  Set your credentials in PowerShell:
    ```powershell
    $env:MLFLOW_TRACKING_URI="https://dagshub.com/<your-username>/<your-repo>.mlflow"
    $env:MLFLOW_TRACKING_USERNAME="<your-username>"
    $env:MLFLOW_TRACKING_PASSWORD="<your-token>"
    ```
3.  Run the training:
    ```bash
    python src/train.py
    ```

### Option B: Local Docker (Self-Hosted) 🐳
*Best for understanding infrastructure.*

1.  Start the MLflow server:
    ```bash
    docker-compose up -d --build
    ```
2.  Access UI at `http://localhost:5000`.
3.  Run experiments (automatically connects to localhost):
    ```bash
    python src/train.py
    ```

---

## 📂 Project Structure

```
mlflow-experiment-tracking/
│
├── deploy/                # Production deployment configs
│   ├── docker-compose.prod.yml
│   └── nginx/             # Secure Reverse Proxy
│
├── src/
│   ├── train.py           # Training script (Auto-logging)
│   ├── evaluate.py        # Experiment comparison
│   └── report.py          # PDF Generation
│
├── tests/                 # Automated E2E Tests
├── docker-compose.yml     # Local Development Config
└── README.md              # Documentation
```

---

## 🏆 Deployment guide

*   **[Deployment Guide (Managed / Easy)](DEPLOY_EASY.md)**
*   **[Deployment Guide (Self-Hosted / VPS)](DEPLOY.md)**
