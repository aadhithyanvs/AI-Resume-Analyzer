# AI Resume Analyzer

## 1. Project Purpose

The AI Resume Analyzer is an application that analyses a candidate's resume against a given job description using a locally hosted Large Language Model (LLM).

The application accepts resumes in PDF or TXT format, or as plain text. It extracts structured candidate information, evaluates the candidate's suitability for the provided job description, and returns a structured analysis.

The analysis includes:

- Candidate name
- Resume information in structured JSON format
- Job matching score
- Matched skills
- Missing skills
- Reasoning behind the matching result
- Token usage
- Estimated inference cost

The project reuses the resume extraction prompt and structured output schema developed in Day 4.

## 2. Project Architecture

The application follows a resume extraction and job-matching workflow.

### Architecture Workflow

1. **Input:** The user provides a PDF/TXT resume or plain resume text along with a job description.
2. **Input Validation:** The application validates the uploaded file and checks the provided input.
3. **Resume Extraction:** The application extracts resume information using the Day 4 extraction prompt and structured schema.
4. **Job Matching:** The extracted candidate information is evaluated against the supplied job description.
5. **LLM Processing:** Both extraction and matching use the locally hosted Ollama model `llama3.2:3b`.
6. **Structured Response:** The FastAPI endpoint returns the candidate information, matching score, matched and missing skills, reasoning, token usage, and estimated cost.

### Main Technologies

- Python
- FastAPI
- Ollama
- Llama 3.2 (3B)
- Pydantic
- pypdf
- Uvicorn
- pytest

## 3. Setup and Installation

### Prerequisites

- Python
- Ollama
- Git
- Visual Studio Code with the Jupyter extension

### Install Ollama Model

```bash
ollama pull llama3.2:3b
```

Verify the model using:

```bash
ollama list
```

### Configure Environment Variables

The application uses the following variables:

- `LLM_PROVIDER=ollama`
- `OLLAMA_MODEL=llama3.2:3b`
- `OLLAMA_BASE_URL=http://localhost:11434`

Copy `.env.example` to `.env` in the `resumes` directory. Never commit the actual `.env` file.

### Install Python Dependencies

Install the required Python packages:

```bash
pip install fastapi uvicorn python-multipart python-dotenv pydantic pypdf requests nest-asyncio pytest coverage jupyter ipykernel
```

## 4. Running the Application

### Step 1: Start Ollama

Make sure Ollama is running locally and the required model is available:

```bash
ollama list
```

The application uses the `llama3.2:3b` model.

### Step 2: Configure the Working Directory

Open the `AI-Resume-Analyzer` project in VS Code.

The Day 5 notebook and `.env` file are located in the `resumes` directory. Set the notebook's working directory to that directory before executing its environment configuration cell.

### Step 3: Run the Day 5 Notebook

Open:

`resumes/AI_Resume_Analyzer_Day5.ipynb`

Execute the notebook cells in order, including the final FastAPI server startup cell.

The server starts at:

`http://127.0.0.1:8000`

### Step 4: Access the API

- Health endpoint: `http://127.0.0.1:8000/health`
- Interactive API documentation: `http://127.0.0.1:8000/docs`
- Resume analysis endpoint: `POST /analyze`

## 5. API Usage Example

### Analyze a Resume

The `/analyze` endpoint accepts a resume file or plain resume text along with a job description.

Run the following cURL examples from the project root directory.

### Example 1: Using a PDF Resume

```bash
curl -X POST "http://127.0.0.1:8000/analyze" \
  -F "resume_file=@resumes/pdf/resume_01.pdf" \
  -F "job_description=Looking for a Python developer with FastAPI, SQL and machine learning experience."
```

### Example 2: Using Plain Resume Text

```bash
curl -X POST "http://127.0.0.1:8000/analyze" \
  -F "resume_text=Python developer with experience in FastAPI and SQL." \
  -F "job_description=Looking for a Python developer with FastAPI and SQL experience."
```

The API returns structured candidate information, a matching score, matched skills, missing skills, reasoning, token usage and estimated inference cost.

### Limitations

- The analysis depends on the quality and completeness of the uploaded resume and job description.
- The LLM may extract incorrect, incomplete or misleading information.
- The matching score is an AI-generated estimate and should not be treated as an objective measure of a candidate's ability.
- PDF files with poor formatting or unreadable text may affect extraction accuracy.
- Results should be reviewed by a human before making recruitment decisions.

### Fairness and Responsible Use

The AI Resume Analyzer is designed to assist resume screening, not replace human judgement.

- Do not use the matching score as the sole basis for hiring or rejection.
- Review the extracted information against the original resume.
- Apply consistent, job-related evaluation criteria to all candidates.
- Do not make decisions based on protected or irrelevant personal characteristics.
- Human reviewers should check the AI-generated reasoning and results for potential bias.

The final hiring decision must always remain with a qualified human reviewer.