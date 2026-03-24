# AI Question-Answerer

An AI-powered question answering system using OpenAI's GPT API. Ask any question and get intelligent answers powered by ChatGPT.

## Features

- RESTful API for asking questions
- Powered by OpenAI's GPT-3.5-turbo model
- Simple Flask-based backend
- Easy to deploy and extend

## Prerequisites

- Python 3.8+
- OpenAI API key

## Installation

1. Clone the repository:
```bash
git clone https://github.com/NOAH99AI/ai-question-answerer.git
cd ai-question-answerer
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file and add your OpenAI API key:
```bash
cp .env.example .env
```

Edit `.env` and add your OpenAI API key:
```
OPENAI_API_KEY=sk-...
```

## Running the Application

```bash
python main.py
```

The API will be available at `http://localhost:5000`

## API Usage

### Ask a Question

**Endpoint:** `POST /ask`

**Request:**
```json
{
  "question": "What is the capital of France?"
}
```

**Response:**
```json
{
  "question": "What is the capital of France?",
  "answer": "The capital of France is Paris."
}
```

### Health Check

**Endpoint:** `GET /health`

**Response:**
```json
{
  "status": "healthy"
}
```

## Example Using cURL

```bash
curl -X POST http://localhost:5000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Explain quantum computing in simple terms"}'
```

## Getting an OpenAI API Key

1. Go to https://platform.openai.com/api-keys
2. Create a new API key
3. Copy it to your `.env` file

## Future Enhancements

- Add conversation history/memory
- Support for different OpenAI models (GPT-4)
- Rate limiting and authentication
- Web frontend UI
- Database to store questions and answers
- Streaming responses

## License

MIT License