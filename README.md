# Quiz Maker Telegram Bot

A Telegram bot that lets users add multiple-choice questions, take a quiz from the shared pool, and view past scores. Data is stored in SQLite.

## Features

- **Add Question** — Submit a question with four options and the correct answer index (1–4).
- **Take Quiz** — Answer all stored questions in order; score is saved per attempt.
- **My Results** — List past scores and your average.

## Requirements

- Python 3
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

Install dependencies:

```bash
pip install pyTelegramBotAPI python-dotenv
```

## Setup

1. Clone or copy this repository.

2. Create your environment file from the example:

   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and set `BOT_TOKEN` to your bot token. Optionally change `db_name` (default: `quiz.db`).

4. Initialize the database tables:

   ```bash
   python schema.py
   ```

5. *(Optional)* Load sample questions:

   ```bash
   python seed_data.py
   ```

## Run the bot

```bash
python bot.py
```

The bot uses long polling and runs until you stop the process.

## Adding a question (format)

Send a single line in this shape (pipe-separated, six fields):

```text
Question | Option1 | Option2 | Option3 | Option4 | CorrectOptionNumber
```

`CorrectOptionNumber` must be **1**, **2**, **3**, or **4** (matching the option order).

Example:

```text
What is 2 + 2? | 3 | 4 | 5 | 22 | 2
```

## Project layout

| File | Role |
|------|------|
| `bot.py` | Telegram handlers and quiz flow |
| `query.py` | SQLite read/write helpers |
| `schema.py` | DB path from env and table creation |
| `seed_data.py` | Optional demo questions |
| `.env.example` | Environment variable template |
