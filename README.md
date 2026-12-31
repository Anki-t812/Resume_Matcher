# Resume Matcher

A Python-based tool that compares resumes against a job description using Groq LLMs and structured outputs with Pydantic.

## Features

- Extracts structured information from PDF and DOCX resumes.
- Analyzes resumes against a job description.
- Generates match scores and highlights matching and missing details.
- Identifies the top 2 and lowest 2 matching candidates.

## Tech Stack

- Python
- Groq API
- Pydantic
- PyPDF
- python-docx

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Anki-t812/Resume_Matcher.git
   cd Resume_Matcher
   ```

2. Install dependencies:

   ```bash
   uv sync
   ```

3. Create a `.env` file in the project root:

   ```env
   GROQ_API_KEY=your_api_key
   ```

4. Create a `Resumes` folder in the project root and add your PDF or DOCX files.

5. Run:
   ```bash
   uv run python Resume_Parser.py
   ```

## Note

- Resume files and API credentials are excluded from version control.
- API usage is subject to Groq rate limits.

## Status

Learning project
