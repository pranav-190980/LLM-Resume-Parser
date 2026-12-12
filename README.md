# LLM Resume Parser

An AI-powered Resume Parser built using **Python and Groq LLM API** that extracts meaningful information from resumes and converts unstructured resume content into structured data using Large Language Models (LLMs).

The application supports PDF and DOCX resume formats, extracts their textual content, and uses an LLM to intelligently process and structure the information.

## 🚀 Features

- **PDF Resume Extraction:** Extracts text from PDF resumes using PyPDF.
- **DOCX Resume Extraction:** Reads and extracts content from Word documents using python-docx.
- **LLM Integration:** Uses Groq API to process resume content with Large Language Models.
- **Structured Output:** Converts extracted resume information into structured JSON output.
- **Environment Variable Management:** Securely manages API credentials using python-dotenv.
- **Multiple File Format Support:** Supports both PDF and DOCX resumes.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Groq API | LLM integration and intelligent information extraction |
| LLM | Resume understanding and information processing |
| PyPDF | PDF text extraction |
| python-docx | DOCX document processing |
| python-dotenv | Environment variable management |
| UV | Python package and dependency management |

## 📁 Project Structure

```text
LLM_Resume_Parser/
│
├── .venv/
│
├── resumes/
│
├── src/
│   └── llm_resume_parser/
│       └── __init__.py
│
├── .env
├── .env.example
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
├── resumeParser.py
└── uv.lock
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/LLM-Resume-Parser.git
```

### 2. Navigate to the Project Directory

```bash
cd LLM-Resume-Parser
```

### 3. Install UV

If UV is not already installed:

```bash
pip install uv
```

### 4. Install Project Dependencies

```bash
uv sync
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get your API key from [Groq Console](https://console.groq.com/keys).

**Note:** Never commit your actual API key to GitHub.

### 6. Add Resume Files

Place your PDF or DOCX resume files inside the `resumes/` directory.

### 7. Run the Application

```bash
uv run resumeParser.py
```

## 🔄 Application Workflow

1. **Resume Input:** Provide a resume in PDF or DOCX format.
2. **Text Extraction:** Extract textual content using PyPDF or python-docx.
3. **LLM Processing:** Send the extracted content to the Groq API.
4. **Information Extraction:** The LLM processes the resume and identifies relevant information.
5. **Structured Output:** Return the processed information in JSON format.

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | API key required to access Groq LLM services |

## 🔮 Future Enhancements

- Build an interactive frontend using Streamlit.
- Implement resume ranking and candidate evaluation.
- Add job description and resume matching.
- Support batch resume processing.
- Add automated skill extraction and candidate profiling.

## 👨‍💻 Author

**Pranav Patil**
