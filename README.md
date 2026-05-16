# Telegram Marketing Bot API

Бот для управления маркетинговыми кампаниями с интеграцией AI для ответов на вопросы.

## Используемые библиотеки

- **python-telegram-bot** (20.3) — асинхронный Telegram Bot API
- **sqlalchemy** (2.0.23) + **aiosqlite** (0.19.0) — ORM и асинхронная работа с SQLite БД
- **aiohttp** (3.9.1) — асинхронный HTTP клиент
- **openai** (1.12.0) — интеграция с OpenRouter API (GPT модели)
- **dateparser** (1.1.8) — парсинг дат
- **fuzzywuzzy** (0.18.0) — нечеткий поиск строк
- **python-dotenv** (1.0.0) — загрузка переменных окружения

## Быстрый старт

### 1. Установка зависимостей
```bash
pip install -r requirements.txt
```

### 2. Конфигурация
Создайте файл `.env`:
```
TELEGRAM_TOKEN=your_telegram_bot_token
OPENROUTER_API_KEY=your_openrouter_api_key
DEBUG=True
```

### 3. Запуск бота
```bash
python main.py
```

Бот будет работать асинхронно и готов обрабатывать команды в Telegram.

## Структура проекта

- `config/` — настройки, шаблоны кампаний
- `db/` — модели данных (Campaign, Subtask, Template)
- `ml/` — LLM интеграция и промпты
- `main.py` — точка входа, обработчики Telegram команд
