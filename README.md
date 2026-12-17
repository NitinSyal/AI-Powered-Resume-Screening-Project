# AI-Powered Resume Screening System

## About the Project

The AI-Powered Resume Screening System is a web-based application designed to help HR professionals screen and evaluate candidate resumes based on job requirements.

The system extracts text from PDF resumes, identifies relevant skills, and calculates a resume matching score using TF-IDF and cosine similarity.

## Features

- HR user registration and login
- Admin dashboard and user management
- Create and manage job postings
- Upload PDF resumes
- Automatic text extraction from resumes
- Skill extraction and comparison
- Resume matching score calculation
- Candidate screening and dashboard

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, Flask
- **Database:** MySQL
- **PDF Processing:** PyPDF
- **Machine Learning:** Scikit-learn
- **Text Matching:** TF-IDF and Cosine Similarity

## Project Structure

```text
AI Resume Screening/
│
├── ai/
│   └── resume_matcher.py
│
├── database/
│   └── db.py
│
├── models/
│
├── services/
│
├── static/
│   └── css/
│
├── templates/
│
├── app.py
└── requirements.py
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/NitinSyal/AI-Powered-Resume-Screening-Project.git
```

2. Open the project folder:

```bash
cd AI-Powered-Resume-Screening-Project
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

5. Install the required packages:

```bash
pip install flask mysql-connector-python pypdf scikit-learn
```

6. Configure your MySQL database connection in `database/db.py` and ensure the required database tables are created.

7. Configure a secure Flask secret key before running the application.

8. Run the application:

```bash
python app.py
```

9. Open your browser and visit:

```text
http://127.0.0.1:5000
```

## Resume Matching Method

The project uses:

- PDF text extraction
- Skill identification
- TF-IDF vectorization
- Cosine similarity

These techniques help compare candidate resumes with job descriptions.

## Author

**Nitin Syal**

GitHub: https://github.com/NitinSyal

---

*Developed as an AI-powered resume screening project.*
