# AI-Powered Patient Messaging Assistant

A healthcare-aligned portfolio prototype that classifies patient messages, generates safe structured support responses, escalates urgent cases, and stores conversation history in SQLite.

## Features

- FastAPI REST API with interactive OpenAPI docs
- Intent classification for `screening`, `symptoms`, `follow_up`, `billing`, `urgent`, and `unknown`
- Safety guardrails for urgent symptoms and diagnosis-seeking language
- SQLite conversation history by patient ID
- Static HTML/CSS/JavaScript frontend demo
- Pytest coverage for guardrails, API behavior, and history persistence

## Architecture

```text
frontend/index.html
        |
        | fetch
        v
app/main.py  -> guardrails.py
             -> llm_client.py
             -> database.py -> patient_messages.db
```

The current LLM layer is intentionally mocked with deterministic rules, which keeps the project free to run and easy to test. A real OpenAI or Bedrock client can be added behind `app/llm_client.py` without changing the API contract.

## Run Locally

```bash
cd patient-messaging-ai
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

On Windows, you can also run:

```powershell
.\start_server.ps1
```

Open the API docs at:

```text
http://127.0.0.1:8000/docs
```

Open the demo UI in a browser:

```text
http://127.0.0.1:8000/
```

## API Examples

Health check:

```bash
curl http://127.0.0.1:8000/health
```

Submit a patient message:

```bash
curl -X POST http://127.0.0.1:8000/messages \
  -H "Content-Type: application/json" \
  -d "{\"patient_id\":\"demo-001\",\"message\":\"I have a family history of cancer and want a screening test.\"}"
```

Load conversation history:

```bash
curl http://127.0.0.1:8000/patients/demo-001/messages
```

## Tests

```bash
pytest
```

## Safety Limitations

This is a portfolio prototype and does not provide medical advice. It does not diagnose conditions, make treatment recommendations, or replace clinical judgment. Urgent language is handled with simple keyword guardrails and should be reviewed before use in any real care setting.

## Resume Bullets

- Built a healthcare-aligned AI messaging assistant that classifies patient messages into 6 intents and generates structured support responses.
- Designed FastAPI endpoints for message submission, conversation history, response generation, and escalation handling.
- Implemented safety guardrails for urgent symptoms and diagnosis-seeking requests.
- Added SQLite persistence and pytest coverage for guardrails, API behavior, and message history.
