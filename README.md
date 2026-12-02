# AI-Powered HR Recruitment System

An intelligent, multi-agent HR recruitment application built with **CrewAI, Google Gemini AI, Python, Streamlit, and SQLite**.

The system automates important recruitment activities by analyzing candidate CVs, evaluating technical skills, matching candidates against job descriptions, and generating structured HR evaluation reports.

## Project Overview

Traditional recruitment requires HR professionals to manually review large numbers of CVs. This project uses AI agents to assist with candidate screening and evaluation, helping HR teams organize recruitment workflows more efficiently.

The application provides a web-based dashboard where HR users can upload multiple CVs, enter job requirements, review AI-generated evaluations, manage candidates, and export recruitment reports.

## Key Features

- **Multi-Agent AI Recruitment:** Five specialized CrewAI agents collaborate through a sequential recruitment workflow.
- **Multiple CV Uploads:** Upload multiple candidate CVs in PDF, DOCX, and TXT formats.
- **CV Screening:** Extract and analyze candidate information, education, experience, and skills.
- **Technical Assessment:** Evaluate technical knowledge against job requirements.
- **Job Matching:** Compare candidate qualifications with a specific job description.
- **HR Reporting:** Generate structured candidate evaluation reports.
- **Supervisor Review:** A supervisor agent reviews the results and produces a final assessment.
- **Candidate Dashboard:** View and manage candidate records.
- **Evaluation History:** Access previous candidate evaluations.
- **Candidate Comparison:** Compare candidates for recruitment decisions.
- **HR Decision Management:** Record HR decisions, notes, and review statuses.
- **Excel Reports:** Export recruitment data into Excel.
- **PDF Reports:** Generate downloadable PDF evaluation reports.
- **SQLite Database:** Store candidate information and evaluation history.
- **Google Drive Persistence:** Store the SQLite database in Google Drive when configured.

## AI Agent Architecture

The system contains five specialized AI agents:

| Agent | Responsibility |
|---|---|
| 1. CV Screening Agent | Analyzes CVs and extracts candidate qualifications, skills, education, and experience. |
| 2. Technical Assessment Agent | Evaluates technical skills against the position requirements. |
| 3. Job Matching Agent | Measures candidate suitability for the advertised position. |
| 4. HR Reporting Agent | Prepares structured recruitment evaluation reports. |
| 5. Supervisor Agent | Reviews the previous agents' outputs and provides a final assessment. |

### Recruitment Workflow

1. HR uploads candidate CVs.
2. The system extracts text from each CV.
3. The CV Screening Agent analyzes candidate information.
4. The Technical Assessment Agent evaluates technical qualifications.
5. The Job Matching Agent compares the candidate with the job description.
6. The HR Reporting Agent prepares an evaluation report.
7. The Supervisor Agent reviews the results.
8. Candidate records and evaluation history are saved in SQLite.
9. HR reviews the recommendations and makes the final recruitment decision.

**Note:** The current implementation uses CrewAI's sequential process. The Supervisor Agent performs the final review as the fifth agent; it is not configured as a hierarchical CrewAI manager.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| CrewAI | Multi-agent orchestration |
| Google Gemini AI | Large language model |
| Streamlit | Web application interface |
| SQLite | Candidate database |
| Pandas | Data processing |
| OpenPyXL | Excel report generation |
| PyPDF | PDF text extraction |
| Python-docx | DOCX text extraction |
| ReportLab | PDF report generation |
| Google Colab | Development and execution environment |

## Project Structure

```text
HR-Recruitment-System/
│
├── app.py
│   └── Main Streamlit application
│
├── requirements.txt
│   └── Project dependencies
│
├── README.md
│   └── Project documentation
│
└── hr_recruitment.db
    └── SQLite database (created when the app runs)
```

The database file may instead be stored in Google Drive if you configured persistent storage.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/HR-Recruitment-System.git
```

```bash
cd HR-Recruitment-System
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install the dependencies directly:

```bash
pip install -U "crewai[google-genai]" streamlit pypdf python-docx pandas openpyxl reportlab
```

### 3. Configure Google Gemini API Key

Get an API key from:

https://aistudio.google.com/apikey

The application requires a valid Gemini API key to execute the AI agents.

Enter the API key in the application's API key field.

**Security:** Never upload your API key to GitHub or hardcode it in public source code.

### 4. Run the Application

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit, usually:

```text
http://localhost:8501
```

## Running in Google Colab

1. Open your Google Colab notebook.
2. Install the required dependencies.
3. Upload or create `app.py`.
4. Configure your Gemini API key in the application.
5. Start Streamlit on port 8501.
6. Open the application using the Google Colab proxy URL.

For database persistence, mount Google Drive and configure the database path to a folder in your Drive.

## Application Modules

### Dashboard
Displays recruitment statistics and candidate overview.

### New Recruitment
Allows HR users to upload CVs, enter job titles and descriptions, and start AI-based candidate evaluation.

### Candidates
Displays candidate records and recruitment information.

### Evaluation History
Shows previous AI recruitment evaluations.

### Candidate Comparison
Allows HR users to compare candidate evaluation results.

### Reports
Generates Excel and PDF recruitment reports.

### HR Decisions
Allows HR users to record decisions, notes, and candidate review statuses.

## Future Improvements

- Hierarchical CrewAI agent architecture.
- Resume ranking and advanced candidate scoring.
- OCR support for scanned CVs.
- Semantic search using vector databases.
- Interview question generation.
- AI-powered interview assistance.
- Email notifications for shortlisted candidates.
- Authentication and role-based access control.
- Secure cloud database integration.
- Deployment on Streamlit Community Cloud or another production hosting platform.
- Candidate consent, retention, and data deletion controls.

## Responsible AI and Privacy

This application is an AI-assisted recruitment prototype.

AI-generated scores and recommendations should not be treated as final hiring decisions. Human HR professionals must independently review candidate qualifications and make recruitment decisions.

Before using real candidate information, implement appropriate authentication, access controls, secure storage, encryption, candidate consent, and data-retention policies.

Avoid uploading confidential CVs to public repositories or sharing candidate personal information without authorization.

## Author

**Zabi Ullah Khan**

Areas of Interest:
- Artificial Intelligence
- Multi-Agent AI Systems
- Cybersecurity
- Network Security
- AI Automation

## License

This project is available for educational and portfolio purposes. Add an appropriate open-source license before distributing it for reuse.

---

**Built with Python, CrewAI, Gemini AI, and Streamlit.**
