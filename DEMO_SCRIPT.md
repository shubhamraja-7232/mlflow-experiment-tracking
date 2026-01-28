# 🎬 Live Demo Script

Use this script when showing your project to an interviewer or friend.

**Prerequisites:**
1.  Have your **Dagshub Project Page** open in a browser.
2.  Have your **VS Code / Terminal** open.
3.  Ensure your `dev` environment variables are set (as per `DEPLOY_EASY.md`).

---

## 🟢 Step 1: The Setup (1 Minute)

**Say:** *"This is my end-to-end MLflow Experiment Tracking system. It allows me to track model performance across different runs automatically."*

**Action:**
1.  Show the **Dagshub UI** on your screen.
2.  Point out the **Experiment Table** (list of runs).
3.  **Say:** *"As you can see, I have history of my past experiments here. Now, let me show you how adding a new experiment works in real-time."*

## 🟡 Step 2: The Action (2 Minutes)

**Say:** *"I'm going to run a training script locally. It connects to this remote server securely using environment variables, so I don't need to hardcode credentials."*

**Action:**
1.  Switch to **VS Code**.
2.  Open `src/train.py` and change a parameter (e.g., change `C=1.0` to `C=0.5`).
    *   *Optional: Comment on why you are changing it: "I'm adjusting the regularization strength."*
3.  Open the **Terminal** and run:
    ```powershell
    python src/train.py
    ```
4.  Wait for the output: `Run logged in MLflow`.

## 🔴 Step 3: The Payoff (1 Minute)

**Say:** *"Now that the run is complete, let's see it in the dashboard."*

**Action:**
1.  Switch back to the **Dagshub Browser Tab**.
2.  **Refresh the page.**
3.  Show the **New Row** that just appeared at the top.
4.  Click on it to show the **Metrics** (Accuracy, Precision) and **Parameters**.
5.  **Say:** *"And just like that, the model metadata, metrics, and artifacts are preserved in the cloud. I can now compare this against my previous baselines."*

---

## 🧊 Bonus: Comparing Models (Optional)

**Action:**
1.  Select **two checkboxes** (your new run and an old run).
2.  Click **"Compare"**.
3.  Show the **Parallel Coordinates Plot** or **Side-by-Side Metadata**.
4.  **Say:** *"MLflow makes it trivial to visualize trade-offs between different hyperparameters."*
