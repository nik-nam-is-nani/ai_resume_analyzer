# AI Resume Analyzer

Compare your resume with a job description and get an AI-powered match analysis — including a match score, skills gap, strengths, and improvement suggestions.

## ✨ Features

- 📊 **Match Score** — Estimated resume-to-job match percentage with a visual progress bar
- ✅ **Matching Skills** — Skills from your resume that align with the job
- ❌ **Missing Skills** — Skills the job requires but your resume lacks
- 💪 **Strengths** — Key strengths identified in your resume
- 🚀 **Improvement Suggestions** — Actionable tips to boost your match
- 📝 **AI Summary** — A concise overall assessment
- 📱 **Responsive** — Works on desktop and mobile

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript (vanilla)
- **Backend:** n8n workflow (webhook) for AI-powered analysis
- **Hosting:** Static — any static host (GitHub Pages, Netlify, Vercel)

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/nik-nam-is-nani/AI_student_assistant.git
cd AI_student_assistant/ai-resume-analyzer
```

### 2. Configure the webhook

Open `script.js` and update the `WEBHOOK_URL` with your own n8n webhook endpoint:

```js
const WEBHOOK_URL = "https://your-n8n-instance.com/webhook/resume-analyser";
```

### 3. Run locally

Just open `index.html` in your browser, or serve it with a local server:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## 📁 Project Structure

```
ai-resume-analyzer/
├── index.html   # Main page with form and result sections
├── style.css    # Styling and responsive layout
└── script.js    # Form handling and webhook communication
```

## 📸 How It Works

1. Paste your resume content into the **Resume** field.
2. Paste the job description into the **Job Description** field.
3. Click **Analyze Resume**.
4. The app sends your data to an n8n webhook which uses AI to analyze and return:
   - Match score (0–100%)
   - Matching & missing skills
   - Strengths & improvement suggestions
   - Overall summary

## ⚠️ Notes

- This is a **client-side** static app — no build step required.
- Results are AI-generated estimates for learning purposes.
- Requires an active n8n webhook endpoint to function.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
