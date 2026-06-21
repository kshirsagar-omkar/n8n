# 📧 Automated Email Outreach — Internship Applications (Optimized)

An **n8n workflow** that automates personalized internship outreach emails at scale. It reads contact data from a Google Sheet, downloads your resume from Google Drive, and sends individually addressed emails via Gmail — each with your resume attached.

> **GitHub Repository:**  
> [https://github.com/kshirsagar-omkar/n8n/blob/main/Automated%20Email%20Outreach%20-%20Internship%20Applications%20(Optimized).json](https://github.com/kshirsagar-omkar/n8n/blob/main/Automated%20Email%20Outreach%20-%20Internship%20Applications%20(Optimized).json)

---

## 📑 Table of Contents

1. [Overview](#overview)
2. [Workflow Architecture](#workflow-architecture)
3. [Prerequisites](#prerequisites)
4. [Step 1 — Install & Run n8n](#step-1--install--run-n8n)
5. [Step 2 — Prepare Your Google Sheet](#step-2--prepare-your-google-sheet)
6. [Step 3 — Upload Your Resume to Google Drive](#step-3--upload-your-resume-to-google-drive)
7. [Step 4 — Set Up Google Cloud OAuth Credentials](#step-4--set-up-google-cloud-oauth-credentials)
8. [Step 5 — Import the Workflow into n8n](#step-5--import-the-workflow-into-n8n)
9. [Step 6 — Configure Credentials in n8n](#step-6--configure-credentials-in-n8n)
10. [Step 7 — Update Workflow Placeholders](#step-7--update-workflow-placeholders)
11. [Step 8 — Test the Workflow](#step-8--test-the-workflow)
12. [Step 9 — Activate for Production](#step-9--activate-for-production)
13. [Workflow Nodes Explained](#workflow-nodes-explained)
14. [Customizing the Email Template](#customizing-the-email-template)
15. [Troubleshooting](#troubleshooting)
16. [License](#license)

---

## Overview

| Feature | Detail |
|---|---|
| **Platform** | [n8n](https://n8n.io) (self-hosted or cloud) |
| **Trigger** | Manual (click "Test workflow") |
| **Data Source** | Google Sheets |
| **Attachment** | Resume PDF from Google Drive |
| **Email Provider** | Gmail (OAuth 2.0) |
| **Optimization** | Resume is downloaded **once** (in parallel), then merged with every contact row — no redundant downloads |

---

## Workflow Architecture

```
┌─────────────────────────────┐
│  Manual Trigger             │
│  (Click "Test workflow")    │
└──────────┬──────────────────┘
           │
     ┌─────┴──────┐
     │  PARALLEL   │
     ▼             ▼
┌──────────┐  ┌───────────────┐
│ Read     │  │ Download      │
│ Google   │  │ Resume PDF    │
│ Sheet    │  │ (Google Drive)│
└────┬─────┘  └──────┬────────┘
     │               │
     ▼               │
┌──────────┐         │
│ Skip     │         │
│ Empty    │         │
│ Emails   │         │
└────┬─────┘         │
     │               │
     ▼               ▼
┌────────────────────────────┐
│ Merge: Attach Resume       │
│ to Each Row (Cross Join)   │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│ Send Outreach Email        │
│ (Gmail with attachment)    │
└────────────────────────────┘
```

---

## Prerequisites

Before starting, make sure you have the following ready:

- [ ] **Node.js** (v18 or later) — [Download Node.js](https://nodejs.org/)
- [ ] **n8n** installed locally or access to [n8n Cloud](https://n8n.io/cloud/)
- [ ] A **Google Account** with Gmail enabled
- [ ] A **Google Cloud Project** with OAuth 2.0 credentials
- [ ] A **Google Sheet** with contact data (Name, Email, Company)
- [ ] Your **Resume PDF** uploaded to Google Drive

---

## Step 1 — Install & Run n8n

### Option A: Install via npm (Recommended for local use)

```bash
# Install n8n globally
npm install n8n -g

# Start n8n
n8n start
```

n8n will be available at **http://localhost:5678**

### Option B: Run via Docker

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

### Option C: Use n8n Cloud

Sign up at [https://n8n.io/cloud/](https://n8n.io/cloud/) — no installation required.

### First Launch

1. Open **http://localhost:5678** in your browser.
2. Create your **owner account** (email + password).
3. You will land on the n8n **Dashboard**.

---

## Step 2 — Prepare Your Google Sheet

1. Open [Google Sheets](https://sheets.google.com/) and create a new spreadsheet.
2. Name it something recognizable (e.g., `EmployeesList`).
3. Set up the following columns in **Row 1** (header row):

| Column A | Column B | Column C |
|----------|----------|----------|
| **Name** | **Email** | **Company** |

4. Fill in the rows with the contacts you want to reach out to:

| Name | Email | Company |
|------|-------|---------|
| John Doe | john@example.com | Acme Corp |
| Jane Smith | jane@techstartup.io | TechStartup |

5. **Copy the Sheet ID** from the URL:
   ```
   https://docs.google.com/spreadsheets/d/XXXXXXXXXXXXXXXXX/edit
                                          ^^^^^^^^^^^^^^^^^^
                                          This is your Sheet ID
   ```

> **Important:** The column headers must be **exactly** `Name`, `Email`, and `Company` (case-sensitive) for the workflow to function correctly.

---

## Step 3 — Upload Your Resume to Google Drive

1. Open [Google Drive](https://drive.google.com/).
2. Upload your resume as a **PDF** file.
3. Right-click the uploaded file → **Share** → set to **"Anyone with the link"** (or ensure your n8n service account has access).
4. **Copy the File ID** from the sharing link:
   ```
   https://drive.google.com/file/d/XXXXXXXXXXXXXXXXX/view
                                    ^^^^^^^^^^^^^^^^^^
                                    This is your File ID
   ```

---

## Step 4 — Set Up Google Cloud OAuth Credentials

This is the most critical step. The workflow requires OAuth 2.0 credentials for three Google services: **Sheets**, **Drive**, and **Gmail**.

### 4.1 — Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Click the project dropdown at the top → **New Project**.
3. Name it (e.g., `n8n-email-outreach`) → **Create**.
4. Select the newly created project.

### 4.2 — Enable Required APIs

Navigate to **APIs & Services → Library** and enable each of the following:

| API | Search Term | Purpose |
|-----|-------------|---------|
| Google Sheets API | `Google Sheets API` | Read contact data |
| Google Drive API | `Google Drive API` | Download resume PDF |
| Gmail API | `Gmail API` | Send outreach emails |

Click **Enable** for each API.

### 4.3 — Configure the OAuth Consent Screen

1. Go to **APIs & Services → OAuth consent screen**.
2. Select **External** (or **Internal** if using Google Workspace).
3. Fill in the required fields:
   - **App name:** `n8n Email Outreach`
   - **User support email:** Your email
   - **Developer contact email:** Your email
4. Click **Save and Continue**.
5. On the **Scopes** page, click **Add or Remove Scopes** and add:
   - `https://www.googleapis.com/auth/spreadsheets.readonly`
   - `https://www.googleapis.com/auth/drive.readonly`
   - `https://www.googleapis.com/auth/gmail.send`
6. Click **Save and Continue**.
7. On the **Test users** page, add your Gmail address → **Save and Continue**.

### 4.4 — Create OAuth 2.0 Client ID

1. Go to **APIs & Services → Credentials**.
2. Click **+ Create Credentials → OAuth client ID**.
3. **Application type:** Web application.
4. **Name:** `n8n OAuth Client`.
5. Under **Authorized redirect URIs**, add:
   ```
   http://localhost:5678/rest/oauth2-credential/callback
   ```
   > For n8n Cloud, use: `https://YOUR-INSTANCE.app.n8n.cloud/rest/oauth2-credential/callback`
6. Click **Create**.
7. **Copy** the **Client ID** and **Client Secret** — you will need these in n8n.

---

## Step 5 — Import the Workflow into n8n

1. Download the workflow JSON file from GitHub:
   - [Download Workflow JSON](https://github.com/kshirsagar-omkar/n8n/blob/main/Automated%20Email%20Outreach%20-%20Internship%20Applications%20(Optimized).json)
   - Click the **Raw** button, then **Save As** to download the `.json` file.

2. In n8n, go to **Workflows** → click the **⋮ menu** (or **Import from File**).
3. Select the downloaded JSON file.
4. The workflow will appear with all 6 nodes pre-configured.

---

## Step 6 — Configure Credentials in n8n

You need to create **three** OAuth 2.0 credentials in n8n:

### 6.1 — Google Sheets OAuth2

1. In n8n, go to **Settings → Credentials → Add Credential**.
2. Search for **Google Sheets API (OAuth2)**.
3. Paste your **Client ID** and **Client Secret**.
4. Click **Sign in with Google** → authorize access.
5. Click **Save**.

### 6.2 — Google Drive OAuth2

1. Add another credential → search for **Google Drive API (OAuth2)**.
2. Paste the same **Client ID** and **Client Secret**.
3. Click **Sign in with Google** → authorize access.
4. Click **Save**.

### 6.3 — Gmail OAuth2

1. Add another credential → search for **Gmail (OAuth2)**.
2. Paste the same **Client ID** and **Client Secret**.
3. Click **Sign in with Google** → authorize access.
4. Click **Save**.

### Link Credentials to Nodes

Open each node in the workflow and select the corresponding credential:

| Node | Credential to Select |
|------|---------------------|
| **Read Google Sheet** | Google Sheets OAuth2 |
| **Download Resume PDF** | Google Drive OAuth2 |
| **Send Outreach Email** | Gmail OAuth2 |

---

## Step 7 — Update Workflow Placeholders

Open the workflow and update the following placeholders in each node:

### 📄 Read Google Sheet Node

| Placeholder | Replace With |
|-------------|-------------|
| `YOUR_GOOGLE_SHEET_ID` | Your Google Sheet ID (from Step 2) |

### 📎 Download Resume PDF Node

| Placeholder | Replace With |
|-------------|-------------|
| `YOUR_GOOGLE_DRIVE_FILE_ID` | Your resume's Google Drive File ID (from Step 3) |

### ✉️ Send Outreach Email Node

Open the node and edit the **email body** to replace these placeholders:

| Placeholder | Replace With |
|-------------|-------------|
| `YOUR_NAME` | Your full name |
| `YOUR_PORTFOLIO_URL` | Your portfolio website URL |
| `YOUR_PHONE_NUMBER` | Your phone number |
| `YOUR_EMAIL` | Your email address |

---

## Step 8 — Test the Workflow

1. Click the **"Test workflow"** button in n8n (the play ▶ button).
2. The workflow will execute and show green checkmarks on successful nodes.
3. **Verify:**
   - Check your **Gmail Sent** folder — emails should appear there.
   - Check the recipient inbox (use a test email first).
   - Ensure the **resume PDF** is attached correctly.

> **⚠️ Tip:** Start with **1-2 test rows** in your Google Sheet before running on the full list. This prevents accidentally sending emails to all contacts.

---

## Step 9 — Activate for Production

Once testing is successful:

1. Add all your target contacts to the Google Sheet.
2. Click the **"Test workflow"** button to run it.
3. Monitor the execution in **n8n → Executions** to confirm all emails were sent.

> **Note:** This workflow uses a **manual trigger**, so it runs only when you click "Test workflow." To automate it on a schedule, replace the Manual Trigger node with a **Schedule Trigger** (e.g., run daily at 9 AM).

---

## Workflow Nodes Explained

### 1. Manual Trigger
- **Type:** `n8n-nodes-base.manualTrigger`
- **Purpose:** Starts the workflow when you click "Test workflow."
- **Output:** Triggers both the Google Sheet read and the resume download **in parallel**.

### 2. Read Google Sheet
- **Type:** `n8n-nodes-base.googleSheets` (v4.5)
- **Purpose:** Reads all rows from the specified Google Sheet.
- **Output:** An array of items, each containing `Name`, `Email`, and `Company` fields.

### 3. Skip Empty Emails
- **Type:** `n8n-nodes-base.if` (v2.2)
- **Purpose:** Filters out rows where the `Email` field is empty.
- **Condition:** `Email` is not empty (string, strict validation).
- **True output →** Proceeds to the merge node.
- **False output →** Row is silently discarded.

### 4. Download Resume PDF
- **Type:** `n8n-nodes-base.googleDrive` (v3)
- **Purpose:** Downloads your resume PDF from Google Drive **once**.
- **Key Optimization:** Runs in **parallel** with the sheet read — not inside the per-row loop. This means the resume is downloaded a single time, regardless of how many contacts you have.

### 5. Attach Resume to Each Row (Merge)
- **Type:** `n8n-nodes-base.merge` (v3.1)
- **Mode:** `combineAll` (Cross Join)
- **Purpose:** Combines every filtered sheet row (Input 1) with the single resume binary (Input 2). Each output item has **both** the row's JSON data (Name, Email, Company) **and** the resume's binary data.

### 6. Send Outreach Email
- **Type:** `n8n-nodes-base.gmail` (v2.1)
- **Purpose:** Sends a personalized HTML email to each contact with the resume attached.
- **Personalization:** Uses expressions like `{{ $json.Name.split(' ')[0] }}` for the first name and `{{ $json.Company }}` for the company name.

---

## Customizing the Email Template

The email is written in HTML inside the **Send Outreach Email** node. Here is the default template:

```html
<p>Dear {{ $json.Name.split(' ')[0] }},</p>

<p>I am YOUR_NAME, an undergraduate pursuing a degree in IT with
proficiency in C, C++, and Java. I am very interested in internship
opportunities at <strong>{{ $json.Company }}</strong>.</p>

<p>I have attached my resume for your review. I would sincerely
appreciate it if you could take a moment to go through it. You can
also view my portfolio here:</p>

<p><a href="YOUR_PORTFOLIO_URL">YOUR_PORTFOLIO_URL</a></p>

<p>Thank you for your time and consideration.</p>

<p>
Sincerely,<br>
YOUR_NAME<br>
YOUR_PHONE_NUMBER<br>
<a href="mailto:YOUR_EMAIL">YOUR_EMAIL</a>
</p>
```

### How to Customize:
1. Open the **Send Outreach Email** node in n8n.
2. Click the **Message** field to edit the HTML.
3. Use n8n expressions like `{{ $json.ColumnName }}` to insert dynamic data.
4. To add new fields (e.g., `Position`), add a corresponding column to your Google Sheet.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **"Authentication failed"** | Re-authorize your Google OAuth credentials in n8n Settings → Credentials. |
| **"Sheet not found"** | Verify the Google Sheet ID is correct and the sheet is shared with your Google account. |
| **"File not found" (Drive)** | Verify the Google Drive File ID is correct and the file has appropriate sharing permissions. |
| **Emails not arriving** | Check your Gmail **Sent** folder. Check spam folders on the recipient side. Ensure Gmail API is enabled. |
| **Empty email body** | Ensure your Google Sheet column headers are exactly `Name`, `Email`, and `Company` (case-sensitive). |
| **Resume not attached** | Confirm the merge node has **two inputs** connected: filtered rows (Input 1) and resume binary (Input 2). |
| **OAuth redirect mismatch** | Ensure the redirect URI in Google Cloud Console exactly matches your n8n instance URL. |
| **"Daily limit exceeded"** | Gmail has sending limits (~500/day for regular accounts, ~2000/day for Workspace). Spread across multiple days. |

---

## License

This project is open source. Feel free to use, modify, and distribute it.

---

<p align="center">
  <strong>Built with ❤️ using <a href="https://n8n.io">n8n</a></strong>
</p>
