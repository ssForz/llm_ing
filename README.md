# llm_ing

## Подключение Yandex AI Studio

1. В каталоге репозитория открыть файл `.env` в Блокноте. Если файла ещё нет, создать его копированием `.env.example`.
2. Указать секретную часть API-ключа и идентификатор каталога Yandex Cloud:

   ```dotenv
   YANDEX_API_KEY=
   YANDEX_FOLDER_ID=
   ```

3. Сохранить файл. Ключу необходим доступ к генерации моделей, а сервисному аккаунту — роль `ai.languageModels.user` в соответствующем каталоге.
4. Проверить наличие активного платёжного аккаунта и условия тарификации в Yandex Cloud. Запросы к моделям могут списывать средства или расходовать доступный грант.

Файл `.env` исключён из Git. Секреты не следует добавлять в ноутбуки или публиковать.

## Запуск первой практики

В PowerShell из папки репозитория установить зависимости в виртуальное окружение:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Открыть `practice_01_work_with_llm.ipynb` в VS Code или Jupyter, выбрать Python из `.venv` и выполнить ячейки сверху вниз. После проверки результатов сохранить ноутбук.

Ноутбук использует `yandexgpt/rc` и отправляет запросы при запуске ячеек с экспериментами. Повторный запуск создаёт новые запросы.

Документация

- [Подключение к AI Studio](https://staging.aistudio.yandex.cloud/ru/docs/ai-studio/quickstart/)
- [Структурированный вывод](https://staging.aistudio.yandex.cloud/en/docs/ai-studio/operations/generation/completions-structured)
- [Тарификация](https://staging.aistudio.yandex.cloud/ru/docs/ai-studio/pricing)


## Практика с Langfuse

Ноутбук `practice_01.ipynb` выполняет запросы к Yandex AI Studio и сохраняет трейсы в `.local_traces/practice_01.jsonl`. Эта папка исключена из Git. В ней содержатся тексты запросов и ответов.

Для экспорта создать ключи проекта Langfuse и добавить в существующий `.env` переменные `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` и `LANGFUSE_BASE_URL`. Адрес должен соответствовать региону проекта, например `https://cloud.langfuse.com` для EU.

Установить зависимости из каталога репозитория в PowerShell

```powershell
& .\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Сначала выполнить ноутбук при доступном Yandex AI Studio. Затем переключить VPN при необходимости и отдельно отправить сохранённые трейсы

```powershell
& .\.venv\Scripts\python.exe export_langfuse.py
```

Экспорт использует OTLP/HTTP. Успешно отправленные записи отмечаются в `.local_traces/langfuse_sent.json`. При сетевой ошибке оставшиеся записи сохраняются для повторной попытки. При обрыве связи после приёма сервером повторная отправка может создать дубликат.

Ошибка HTTP 403 может указывать на неверный регион или ключи другого проекта. Проверить адрес проекта и пару ключей в настройках Langfuse. Повторный запуск экспортера не вызывает YandexGPT.

- [Ключи Langfuse](https://langfuse.com/faq/all/where-are-langfuse-api-keys)
- [Экспорт OpenTelemetry](https://langfuse.com/integrations/native/opentelemetry)
