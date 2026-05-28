# Flask Chatbot

A simple web chatbot built with Flask and Hugging Face Transformers.
It uses `facebook/blenderbot-400M-distill` to generate responses and serves a browser-based chat UI.

## Features

- Flask backend with a `/chatbot` API endpoint
- Web UI for sending and receiving chat messages
- In-memory conversation history for context across turns
- CORS enabled for client-side requests

## Tech Stack

- Python
- Flask
- Transformers (Hugging Face)
- PyTorch

## Project Structure

```text
flask-chatbot/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── css/
    └── script.js
```

## Run Locally

1. Clone the repository:

```bash
git clone https://github.com/AmaniNajlaoui/flask-chatbot.git
cd flask-chatbot
```

2. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Start the app:

```bash
python app.py
```

5. Open in your browser:

```text
http://127.0.0.1:5000
```

## Notes

- The conversation history is stored in memory (`conversation_history` in `app.py`) and resets when the server restarts.
- As history grows, response generation can become slower due to longer prompts.
