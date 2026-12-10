# Python AI Chatbot

A beginner-friendly Python command-line AI chatbot powered by the Google Gemini API (`google-genai`), featuring multi-turn conversation memory, formatted console output, and an offline demo mode.

## Features

- **Gemini API Integration:** Uses `google-genai` with multi-turn chat history (`ChatEngine` in `ai_engine.py`), defaulting to `gemini-3.5-flash-lite`.
- **Automatic Model Fallback:** If a custom `GEMINI_MODEL` returns a `404` error, `ChatEngine` retries once with `gemini-3.5-flash-lite` while preserving conversation history.
- **Offline Demo Mode:** Works without an API key or internet connection via `--offline` (or when prompted after a missing-key error), supporting basic queries about Generative AI, machine learning, Python, and real-world applications.
- **Readable Terminal Output:** Prints a `"PYTHON AI CHATBOT"` banner and wraps prose paragraphs to 40 characters while preserving numbered lists (`utils.py`).
- **Graceful Exit:** Supports `exit`, `quit`, `bye`, or `Ctrl+C`.

## Project Structure

```text
chatbot/
├── main.py            # Entry point, CLI flags, and interactive chat loop
├── ai_engine.py       # Gemini client, chat session, and offline fallback logic
├── utils.py           # Banner, user input helpers, and response wrapping
├── .env.example       # Environment variable template (GEMINI_API_KEY, GEMINI_MODEL)
├── requirements.txt   # Python dependencies (google-genai, python-dotenv)
└── README.md          # Project documentation and setup guide
```

## Prerequisites

- Python 3.10+ (uses `X | Y` union type syntax)
- A Google Gemini API key (optional if using `--offline` demo mode)

## Setup & Run (Windows PowerShell)

1. Open a terminal in the `chatbot` folder:
   ```powershell
   cd chatbot
   ```

2. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   > If a `.venv` folder was copied from another computer and fails with a missing Python path, delete it first and recreate it:
   > ```powershell
   > Remove-Item -Recurse -Force .venv
   > python -m venv .venv
   > .\.venv\Scripts\Activate.ps1
   > ```

3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

4. Configure your environment variables:
   ```powershell
   copy .env.example .env
   ```
   Open `.env` and set your API key:
   ```env
   GEMINI_API_KEY=your_actual_api_key
   # Optional: override the default model (gemini-3.5-flash-lite)
   # GEMINI_MODEL=gemini-3.5-flash-lite
   ```

5. Run the chatbot:
   ```powershell
   python main.py
   ```
   To launch offline demo mode directly without an API key:
   ```powershell
   python main.py --offline
   ```
   *(If `GEMINI_API_KEY` is missing or left as `your_key_here`, the app prints setup steps and asks whether to start in offline demo mode.)*

## Troubleshooting

- **PowerShell blocks `Activate.ps1`:** Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or run Python directly without activating:
  ```powershell
  .\.venv\Scripts\python.exe main.py
  ```
- **API request errors:** If Gemini returns an error or empty response, the chatbot prints `AI: Sorry, something went wrong. Please try again.` and keeps the session open.

## Sample Output

```text
========================================
           PYTHON AI CHATBOT
========================================

Enter your name: Thrisanth

Welcome Thrisanth!
Ask me anything. Type 'exit' to quit.

Thrisanth: What is Generative AI?

AI:
Generative AI is a type of artificial
intelligence that creates new content
such as text, images, audio and code.

Thrisanth: Give me three real-world applications.

AI:
1. AI chatbots
2. Image generation
3. Code generation

Thrisanth: exit

Thank you for using the chatbot!
```
