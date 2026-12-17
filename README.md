# YouTube AI Summary

An AI-powered YouTube video summarization backend that extracts video transcripts and converts them into structured summaries using Large Language Models.

Built with FastAPI, LangChain and Groq.

## Features

- Extract transcripts using YouTube video IDs
- Generate AI-powered video summaries
- Process transcript content using an LLM
- Generate structured summaries with:
  - Main Idea
  - Key Points
  - Important Insights
- Handle unavailable or insufficient transcripts
- REST API for connecting with a frontend or browser extension

## Tech Stack

- Python
- FastAPI
- Uvicorn
- LangChain
- LangChain Groq
- YouTube Transcript API
- Pydantic
- Groq LLM

## Architecture

```text
YouTube Video
      |
      v
  Video ID
      |
      v
  FastAPI Backend
      |
      v
Transcript Service
      |
      v
Transcript Extraction
      |
      v
Summary Service
      |
      v
  Groq LLM
      |
      v
Structured Summary
      |
      v
  API Response
```

## Project Structure

```text
youtube-ai-summary/
│
├── app.py
├── summary_service.py
├── transcript_service.py
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AkashChaudhary180/youtube-ai-summary.git
cd youtube-ai-summary
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API key

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private.

### 5. Start the backend

```bash
uvicorn app:app --reload
```

The backend runs locally at:

```text
http://127.0.0.1:8000
```

FastAPI documentation:

```text
http://127.0.0.1:8000/docs
```

## API Endpoints

### Health Check

```http
GET /
```

### Generate Summary

```http
POST /summary
```

Request body:

```json
{
  "video_id": "YOUTUBE_VIDEO_ID"
}
```

Example response:

```json
{
  "summary": "# Main Idea\n..."
}
```

## What I Learned

- Building REST APIs using FastAPI
- Extracting YouTube transcripts
- Integrating LLMs using LangChain
- Using Groq for AI-powered text generation
- Separating backend logic into reusable services
- Handling API errors and input validation

## Author

**Akash Chaudhary**

B.Tech Information Technology  
IIIT Una

[GitHub Profile](https://github.com/AkashChaudhary180)
