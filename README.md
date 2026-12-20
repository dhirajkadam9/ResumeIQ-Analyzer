# ResumeIQ — AI-Powered Resume Analyser

> Upload your resume, get an honest score, and know exactly what to fix.

🔗 **Live Demo:** [resumeiq-xw7j.onrender.com](https://resumeiq-xw7j.onrender.com)

> ⏳ Hosted on Render's free tier, so the first load may take 30–60 seconds to wake up.

---

## What is ResumeIQ?

ResumeIQ is a simple AI-powered tool that takes your resume and tells you how strong it actually is. Paste your text or drop in a PDF, optionally add a job description, and within seconds you'll have a score, a skill gap breakdown, and actionable suggestions to improve your chances.

No sign-up. No fluff. Just honest feedback.

---

## Screenshots

### 1. Upload your resume
<img src="screenshots/01-upload.png" alt="Upload page" width="800">

### 2. Get your analysis
<img src="screenshots/02-results-score.png" alt="Resume score" width="800">

<img src="screenshots/03-results-skills.png" alt="Skills and gap analysis" width="800">

<img src="screenshots/04-results-suggestions.png" alt="Improvement suggestions" width="800">

---

## How It Works

1. **Upload your resume**: paste plain text or upload a PDF/TXT file (max 10 MB)
2. **Add a job description**: enables targeted skill matching for the specific role you're after
3. **Get your results**: score breakdown, top skills identified, gap analysis, and improvement tips

---

## Features

- **Resume scoring**: clear breakdown of how your resume performs
- **Skill extraction**: automatically identifies the key skills in your resume
- **Skill gap analysis**: highlights what's missing relative to your target role
- **Improvement suggestions**: actionable, specific tips (not generic advice)
- **Job description matching**: compare your resume against a real job posting
- **File support**: PDF and TXT upload, plus plain text paste

---

## Tech Stack

- **Frontend**: HTML / CSS / JavaScript
- **Backend**: Python, [Flask](https://flask.palletsprojects.com/)
- **AI**: Google Gemini API (`gemini-2.5-flash`) via the `google-genai` SDK
- **PDF parsing**: [pdfplumber](https://github.com/jsvine/pdfplumber)
- **Server**: Gunicorn
- **Deployment**: [Render](https://render.com)

---

## Getting Started Locally

```bash
# Clone the repo
git clone https://github.com/dhirajkadam9/ResumeIQ-Analyzer.git
cd ResumeIQ-Analyzer

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# then open .env and add your Gemini API key

# Run the app
python app.py
```

The app will be available at `http://localhost:5000`.

---

## Environment Variables

Create a `.env` file in the project root:

```
GEMINI_API_KEY=your_api_key_here
```

Get a free API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

---

## Deployment

This project is deployed on **Render**.

To deploy your own instance:
1. Fork this repo
2. Create a new **Web Service** on Render and connect your fork
3. Set the build command to `pip install -r requirements.txt`
4. Set the start command to `gunicorn app:app`
5. Add `GEMINI_API_KEY` under Environment Variables in the Render dashboard
6. Deploy. Render handles the rest

---

Built by [Dhiraj Kadam](https://github.com/dhirajkadam9)
