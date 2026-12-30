# AI Assignment Grading System

A Streamlit application for managing courses, assignments and student submissions. Lecturers can assess submitted work against a marking guide and review the feedback produced by the configured Gemini model.

## Features

- Administrator tools for managing users and courses
- Lecturer tools for creating assignments and reviewing submissions
- Student account and submission workflow
- Assignment instructions and marking rubrics
- AI-assisted assessment and feedback
- Manual grade review and adjustment
- Course and submission analytics
- CSV grade export

## Technology

- Python
- Streamlit
- SQLite
- Pandas and Plotly
- bcrypt for password hashing
- Google Gemini API
- PyPDF2 and python-docx for document extraction

## Requirements

Use Python 3.11 or another Python version supported by the installed dependencies.

## Installation

Open a terminal in this directory and create a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS or Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set the Gemini API key and initial administrator credentials. Use a strong password and do not commit the real `.env` file.

Start the application:

```bash
streamlit run app.py
```

## Initial Administrator

The backend creates an initial administrator only when both `INITIAL_ADMIN_USERNAME` and `INITIAL_ADMIN_PASSWORD` are present in the environment. Remove these variables after the first account has been created.

## AI Assessment

The application uses the Gemini API to assist with grading. The API key is read from `GEMINI_API_KEY`. If the key is not configured, AI grading will not be available.

Generated marks and feedback require lecturer review. The application should not be used as the sole authority for academic decisions.

## Database

The application stores users, courses, assignments, submissions and related records in a local SQLite database named `lms.db`. Back up this file before moving or replacing the application.

## Repository

[View source code](https://github.com/Tommy278710/AI-Assignment-Grading-System)
