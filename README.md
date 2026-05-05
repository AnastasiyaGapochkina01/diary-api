# Diary API на Python + PostgreSQL + systemd

Это простое REST API дневника на FastAPI. Оно позволяет создавать, читать, обновлять и удалять записи дневника.

## Что внутри

- Python 3
- FastAPI
- SQLAlchemy 2
- PostgreSQL
- Uvicorn

## Структура проекта

```text
/opt/diary-api
├── app/
│   └── main.py
├── .env
├── .venv/
├── requirements.txt
```

## API методы

### Проверка состояния

```bash
curl http://127.0.0.1:8000/health
```

### Создать запись

```bash
curl -X POST http://127.0.0.1:8000/entries \
  -H 'Content-Type: application/json' \
  -d '{"title":"Мой день","content":"Сегодня написал API для дневника"}'
```

### Получить список записей

```bash
curl http://127.0.0.1:8000/entries
```

### Получить запись по ID

```bash
curl http://127.0.0.1:8000/entries/1
```

### Обновить запись

```bash
curl -X PUT http://127.0.0.1:8000/entries/1 \
  -H 'Content-Type: application/json' \
  -d '{"title":"Обновленный заголовок","content":"Обновленный текст"}'
```

### Удалить запись

```bash
curl -X DELETE http://127.0.0.1:8000/entries/1
```


### Инициализация БД
```sql
CREATE USER diary_user WITH PASSWORD 'strong_password';
CREATE DATABASE diary_db OWNER diary_user;
GRANT ALL PRIVILEGES ON DATABASE diary_db TO diary_user;
\q
