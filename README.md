# llm_ing

## Подключение OpenRouter

1. В терминале PowerShell перейти в папку `llm_ing`.
2. Скопировать `.env.example` в `.env` и открыть копию в Блокноте.

   ```powershell
   Copy-Item .env.example .env
   notepad .env
   ```

3. После `OPENROUTER_API_KEY=` вставить API-ключ и сохранить файл.

Файл `.env` исключён из Git. Публикация файла и добавление ключа в ноутбук могут привести к утечке ключа.

Для чтения ключа из Python необходимо установить `python-dotenv` и выполнить следующий код в ноутбуке, запущенном из папки `llm_ing`.

```python
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv("OPENROUTER_API_KEY")
if not api_key:
    raise ValueError("В файле .env отсутствует OPENROUTER_API_KEY")
```

Для подключения клиента OpenAI используются `api_key` и адрес `https://openrouter.ai/api/v1`. Значение `api_key` не следует выводить на экран.
