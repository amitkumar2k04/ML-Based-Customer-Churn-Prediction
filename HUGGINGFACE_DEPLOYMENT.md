# 🤗 Deploying to Hugging Face Spaces — Step-by-Step Guide

This guide walks you through deploying the **Customer Churn Prediction** app on [Hugging Face Spaces](https://huggingface.co/spaces) for free.

---

## Prerequisites

- A free [Hugging Face account](https://huggingface.co/join)
- [Git](https://git-scm.com/) installed on your machine
- This repository cloned locally

---

## Step 1 — Create a Hugging Face Account

1. Go to <https://huggingface.co/join>.
2. Sign up with your email, Google, or GitHub account.
3. Verify your email if prompted.

---

## Step 2 — Create a New Space

1. Log in to Hugging Face and click your **profile picture → New Space**, or go directly to <https://huggingface.co/new-space>.
2. Fill in the form:
   - **Owner**: Select your username.
   - **Space name**: `customer-churn-prediction` (or any name you like).
   - **License**: Choose a license (e.g., `MIT`).
   - **SDK**: Select **Streamlit**.
   - **Visibility**: Choose **Public** (free) or **Private**.
3. Click **Create Space**.

Hugging Face will create an empty Git repository for your Space.

---

## Step 3 — Clone Your New Space Locally

Hugging Face will show a command like:

```bash
git clone https://huggingface.co/spaces/YOUR_USERNAME/customer-churn-prediction
```

Run this in your terminal. Replace `YOUR_USERNAME` with your Hugging Face username.

---

## Step 4 — Copy Project Files into the Space

Copy **all** the following files from this repository into the cloned Space folder:

```
app.py
requirements.txt
churn_model.pkl
cleaned_telco_churn.csv
README.md
```

You can do this manually or with a command:

```bash
cp app.py requirements.txt churn_model.pkl cleaned_telco_churn.csv README.md /path/to/customer-churn-prediction/
```

> **Important:** The `README.md` already contains the Hugging Face Spaces metadata
> (YAML frontmatter at the top) that tells Hugging Face to use the Streamlit SDK
> and run `app.py`. Do not remove the `---` block at the top of the file.

---

## Step 5 — Verify the README.md Metadata

Open the `README.md` in the Space folder and make sure the **top of the file** has:

```yaml
---
title: Customer Churn Prediction
emoji: 📊
colorFrom: blue
colorTo: red
sdk: streamlit
sdk_version: 1.44.1
app_file: app.py
pinned: false
---
```

This YAML frontmatter is what Hugging Face reads to configure your Space.

---

## Step 6 — Push to Hugging Face

Inside the cloned Space folder, run:

```bash
cd customer-churn-prediction
git add .
git commit -m "Add churn prediction app"
git push
```

If prompted for credentials, use your **Hugging Face username** and a **Hugging Face Access Token** as the password. You can create a token at <https://huggingface.co/settings/tokens> (select `write` scope).

---

## Step 7 — Watch It Build

1. Go to your Space page: `https://huggingface.co/spaces/YOUR_USERNAME/customer-churn-prediction`
2. Click the **"Building"** status badge or the **Logs** tab to watch the build progress.
3. Hugging Face will install the dependencies from `requirements.txt` and start `app.py`.
4. Once the status changes to **"Running"**, your app is live!

---

## Step 8 — Use Your Live App

Your app is now publicly accessible at:

```
https://YOUR_USERNAME-customer-churn-prediction.hf.space
```

Share this link with anyone — they can use the churn prediction tool directly in their browser.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Build fails with dependency errors** | Open `requirements.txt` and try relaxing version pins (e.g., change `pandas==2.3.3` to `pandas`). |
| **App shows "Error loading model"** | Make sure `churn_model.pkl` and `cleaned_telco_churn.csv` are committed and pushed to the Space. |
| **Authentication error on push** | Use a Hugging Face Access Token (not your password). Create one at <https://huggingface.co/settings/tokens>. |
| **Space stays in "Building" forever** | Check the **Logs** tab for error details. Common issues include incompatible package versions. |

---

## Updating Your App

To update your deployed app, simply edit the files locally, then:

```bash
git add .
git commit -m "Update app"
git push
```

Hugging Face will automatically rebuild and redeploy your Space.

---

## Additional Resources

- [Hugging Face Spaces Documentation](https://huggingface.co/docs/hub/spaces)
- [Streamlit on Hugging Face Spaces](https://huggingface.co/docs/hub/spaces-sdks-streamlit)
- [Hugging Face Access Tokens](https://huggingface.co/docs/hub/security-tokens)
