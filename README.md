# Resume Screening and Candidate Ranking System

## Project Overview
This project is an ML-based Resume Screening System that automatically analyzes resumes, extracts candidate skills, matches them with job requirements, ranks candidates based on role fit, and identifies missing skills.

## Features
- Resume text extraction from TXT, PDF, and DOCX files.
- Text cleaning and tokenization using NLTK.
- Automatic skill extraction.
- Skill matching with job descriptions.
- Candidate scoring and ranking.
- Skill gap identification.
- Candidate ranking visualization.
- Final screening report exported as CSV.

## Technologies Used
- Python
- NLTK
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- Matplotlib
- Jupyter Notebook
- PyPDF
- Python-docx

## Project Structure
```text
FUTURE_ML_03/
│
├── data/
│   └── job_description.txt
│
├── resumes/
│   ├── candidate_01.txt
│   ├── candidate_02.txt
│   ├── candidate_03.txt
│   ├── test_resume.docx
│   └── test_resume.pdf
│
├── Resume_Screening_System.ipynb
├── resume_screening_results.csv
└── README.md
```

## How It Works
1. Load the job description and candidate resumes.
2. Extract text from supported resume formats.
3. Clean and tokenize resume text.
4. Extract candidate skills.
5. Match candidate skills with job requirements.
6. Calculate candidate match scores.
7. Rank candidates based on role fit.
8. Identify missing skills and generate the final report.

## Output
The system generates:
- Ranked candidate list.
- Candidate match scores.
- Matched skills.
- Missing skills.
- Final CSV screening report.

## Note
This project uses a content-based ranking approach combining skill matching and TF-IDF cosine similarity. It is a demonstration using sample resumes.

## Internship
Future Interns – Machine Learning Internship  
Task 3: Resume Screening and Candidate Ranking System