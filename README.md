# 📄 AI Excuse Letter Generator (n8n)

An automated n8n workflow that generates a professional excuse letter using AI, converts it into a PDF, and emails it to the user.

## ✨ Features

- Collects user information through an n8n Form Trigger
- Uses OpenAI to generate a personalized excuse letter
- Formats the response into a clean HTML template
- Converts the HTML into a PDF using PDF.co
- Automatically sends the generated PDF to the user's email via Gmail

---

## 🛠 Workflow Overview

```text
Form Submission
      │
      ▼
AI Agent (OpenAI)
      │
      ▼
HTML Template
      │
      ▼
PDF.co (HTML → PDF)
      │
      ▼
Gmail (Send PDF)
```

---

## 📦 Nodes Used

| Node               | Purpose                           |
| ------------------ | --------------------------------- |
| On Form Submission | Collects user input               |
| AI Agent           | Generates the excuse letter       |
| OpenAI Chat Model  | AI model used by the agent        |
| Simple Memory      | Maintains conversation context    |
| HTML               | Creates a printable HTML document |
| PDF.co API         | Converts HTML into a PDF          |
| Gmail              | Sends the PDF to the recipient    |

---

## 📥 User Inputs

- Full Name
- Course
- Teacher Name
- Excuse

---

## 📤 Output

The workflow automatically emails the user with:

- 📄 Professional excuse letter
- 📎 PDF attachment

---

## 🔧 Requirements

Before using this workflow, configure the following credentials:

- OpenAI API
- PDF.co API
- Gmail OAuth2

---

## 🚀 Importing

1. Download the workflow JSON.
2. Open n8n.
3. Import the workflow.
4. Configure your credentials.
5. Activate the workflow.
