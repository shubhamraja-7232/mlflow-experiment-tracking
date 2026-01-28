# ☁️ Easy Deployment Guide: Managed MLflow (Dagshub)

If you don't want to manage servers (EC2, Droplets) or Docker, the easiest way to deploy is to use a **Managed MLflow Provider** like **Dagshub**.

**Dagshub** provides a free MLflow server for every repository.

## 🚀 Step 1: Sign up for Dagshub
1.  Go to [https://dagshub.com/](https://dagshub.com/) and Sign Up (you can use your GitHub account).
2.  Click **"New Repository"** -> **"Create new repository"**.
3.  Name it `mlflow-experiment-tracking`.
4.  Click **"Create Repository"**.

## 🔗 Step 2: Get your Tracking URI & Credentials
1.  Inside your new Dagshub repo, click on the **host** button (usually a "Remote" button) or look for **MLflow Tracking URI**.
2.  It will look like this:
    `https://dagshub.com/<your-username>/mlflow-experiment-tracking.mlflow`

You also need your **auth token**:
1.  Go to your user settings -> Tokens.
2.  Create/Copy a token.

## 🏃 Step 3: Run your code with the Setup
You **do not need to change any code!** I have already updated `src/train.py` to check for environment variables.

In your terminal (PowerShell), run these commands before starting training:

```powershell
# 1. Set the Tracking URI
$env:MLFLOW_TRACKING_URI="https://dagshub.com/<your-username>/mlflow-experiment-tracking.mlflow"

# 2. Set Authentication (Replace with your actual username and token)
$env:MLFLOW_TRACKING_USERNAME="<your-dagshub-username>"
$env:MLFLOW_TRACKING_PASSWORD="<your-dagshub-token>"

# 3. Run Training
python src/train.py
```

That's it! Your experiments will now appear on the Dagshub website instead of localhost.

## ⚡ Option 2: Using a .env file (Easier)
You can create a `.env` file in the root directory:

```ini
MLFLOW_TRACKING_URI=https://dagshub.com/<your-username>/mlflow-experiment-tracking.mlflow
MLFLOW_TRACKING_USERNAME=<your-username>
MLFLOW_TRACKING_PASSWORD=<your-token>
```

Then install `python-dotenv`:
```bash
pip install python-dotenv
```
(I can update the code to support `.env` files automatically if you prefer this method).
