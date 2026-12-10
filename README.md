# Resume Screening & Candidate Ranking System

## Future Interns – Machine Learning Internship (Task 3)

### Project Overview
This project develops an automated resume screening system that analyzes candidate resumes and ranks them based on their relevance to a Data Scientist job description.

### Features
- Resume text cleaning and preprocessing.
- Technical skill extraction.
- Job description and resume skill matching.
- Candidate match score calculation.
- Candidate ranking.
- Missing skill identification.
- Final screening report generation.
- CSV export of screening results.

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- NLP
- TF-IDF and Cosine Similarity
- Jupyter Notebook

### Project Structure
```text
Future_Interns_Task3/
│
├── data/
│   └── job_description.txt
│
├── resumes/
│   ├── candidate_01.txt
│   ├── candidate_02.txt
│   └── candidate_03.txt
│
├── Resume_Screening_System.ipynb
├── resume_screening_results.csv
└── README.md
```

### How to Run
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `Resume_Screening_System.ipynb` in Jupyter Notebook.
4. Run all notebook cells.
5. View the candidate ranking and skill gap report.

### Output
The system generates a ranked candidate report containing:
- Candidate rank
- Match score
- Matched skills
- Missing skills

The screening results are also saved as a CSV file.

### Note
The project currently uses synthetic sample resumes for demonstration. Candidate ranking is based on job-related skills and TF-IDF similarity, not on protected personal characteristics. The scores are screening indicators, not final hiring decisions.

### Internship
**Organization:** Future Interns  
**Program:** Machine Learning Internship  
**Task:** Task 3 – Resume Screening System
