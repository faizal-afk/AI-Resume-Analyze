AI Resume Analyzer

A Flask web app that compares your resume with a job description and gives a match score, showing which skills you already have and which are missing. It helps you improve your resume for a specific job.

Features
📤 Upload your resume as a PDF
📋 Paste a job description
📊 Get a match score between your resume and the job
✅ See matching skills found in both
❌ See missing skills to add or learn
🔒 Runs locally, with no paid APIs
Tech Stack

Python · Flask · NLP · scikit-learn (TF-IDF, cosine similarity) · pdfplumber · HTML/CSS

How It Works
Extract: the resume text is read from the PDF using pdfplumber.
Clean: the resume and job description text are cleaned and normalized.
Vectorize: both texts are converted to TF-IDF vectors.
Score: cosine similarity between the two vectors gives the match score.
Compare skills: the app finds which job skills appear in your resume and which are missing.
Resume PDF → text → TF-IDF ┐
                           ├→ cosine similarity → match score
Job description → TF-IDF  ┘
                  └→ matching skills + missing skills

The score is based on text similarity. It is not a real ATS (applicant tracking system) score, but it is a useful guide.

Run Locally
bash
git clone https://github.com/faizal-afk/AI-Resume-Analyze.git
cd AI-Resume-Analyze
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
python app.py

Open http://127.0.0.1:5000, upload a PDF resume, paste a job description and click analyze.

If your main file isn't named app.py, replace it in the last command.

Project Structure
app.py
requirements.txt
templates/
static/
Tips for a Better Score
Use the same keywords and skill names as the job description.
Use a text-based PDF. Scanned or image-only resumes can't be read.
Add the missing skills only if you really have them.
Limitations
Scanned PDFs (images) need OCR first and are not supported.
The score measures keyword and text similarity, not how good a candidate you are.
Skill matching only finds words it recognizes, so unusual skill names may be missed.
Screenshots
<img width="900" height="473" alt="image" src="https://github.com/user-attachments/assets/ffaac2fc-d293-428e-869a-ff01ffed5bcd" /><img width="697" height="447" alt="image" src="https://github.com/user-attachments/assets/b822334e-dbb3-469c-98c4-0e4419ad08a1" /><img width="353" height="436" alt="image" src="https://github.com/user-attachments/assets/0719e437-9247-41be-a1b7-8c41f24d7c52" />


