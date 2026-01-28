# 🚀 Deployment Guide: Secure MLflow Tracking Server

This guide explains how to deploy your MLflow Experiment Tracking System to a Cloud Server (AWS EC2, DigitalOcean Droplet, Azure VM, or Google Compute Engine).

Since MLflow Open Source **does not** have built-in authentication, we have added **Nginx** to provide password protection.

## 📦 Plan Overview

1.  **Provision a Virtual Machine (VM)** (Ubuntu 22.04 LTS recommended).
2.  **Install Docker & Docker Compose** on the VM.
3.  **Transfer code** to the VM.
4.  **Run with Production Config** (uses Nginx for security).

---

## ☁️ Step 1: Provision a Cloud Server

Create an instance on your preferred cloud provider:
*   **AWS**: Launch an **EC2 Instance** (t2.micro is free tier eligible).
*   **DigitalOcean**: Create a **Droplet** (Basic, $6/month).
*   **Azure**: Create a **Virtual Machine** (B1s is free tier).

**Security Group / Firewall Rules:**
*   Allow **SSH (Port 22)** from your IP.
*   Allow **HTTP (Port 80)** from Anywhere (`0.0.0.0/0`).

---

## 🛠 Step 2: Install Docker on the Server

SSH into your server and run:

```bash
# Update packages
sudo apt-get update
sudo apt-get install -y docker.io docker-compose

# Start Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group (optional, to avoid sudo)
sudo usermod -aG docker $USER
```

---

## 📂 Step 3: Deploy the Code

You can copy your project files using `scp` (Secure Copy) or `git`.

**Option A: Using Git (Recommended)**
1.  Push your code to GitHub.
2.  On the server:
    ```bash
    git clone https://github.com/yourusername/mlflow-project.git
    cd mlflow-project/mlflow-experiment-tracking
    ```

**Option B: Using SCP (Copy from local)**
Run this from your local machine:
```bash
scp -r "c:\Users\shubh\Downloads\shubham project\mlflow-experiment-tracking" ubuntu@<YOUR_SERVER_IP>:~/app
```

---

## 🚀 Step 4: Run in Production Mode

We will use the `deployment/docker-compose.prod.yml` file which includes Nginx Authentication.

1.  **Set your username and password** (Change these!):
    ```bash
    export MLFLOW_USERNAME="admin"
    export MLFLOW_PASSWORD="SecurePassword123"
    ```

2.  **Start the services**:
    ```bash
    docker-compose -f deployment/docker-compose.prod.yml up -d --build
    ```

---

## ✅ Step 5: Access Your MLflow Server

Open your browser and go to:
**`http://<YOUR_SERVER_IP>`**

You will be prompted for the username and password you set.
Once logged in, you can see your MLflow experiments!

### 🏃 Running Experiments Remotely

To track experiments from your local machine against this remote server, set the tracking URI in your code or environment:

```python
import mlflow

# Use the IP and Basic Auth credentials
mlflow.set_tracking_uri("http://admin:SecurePassword123@<YOUR_SERVER_IP>")

mlflow.set_experiment("Breast Cancer Classification")
# ... Start Run ...
```
