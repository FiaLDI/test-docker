# Effective Mobile Test Task

## Stack

- Python
- Docker
- Docker Compose
- Nginx

## Запуск

```bash
docker compose up --build
```

## Проверка

```bash
curl http://localhost
```

Ответ

```
Hello from Effective Mobile!
```

## Архитектура

```
Client
    │
    ▼
Nginx (80)
    │
proxy_pass
    │
    ▼
Backend (8080)
```