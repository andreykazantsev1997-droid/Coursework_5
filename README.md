Backend-приложение на Django и Django REST Framework с фоновыми задачами через Celery и Celery Beat, кэшированием/брокером на Redis, базой данных PostgreSQL и веб-сервером Nginx.

## Стек технологий

- Python, Django, Django REST Framework
- PostgreSQL
- Redis
- Celery, Celery Beat
- Nginx
- Docker, Docker Compose
- GitHub Actions (CI/CD)

## Локальный запуск

### 1. Подготовка окружения

Создайте файл `.env` в корне проекта (на основе `.env.example`, если он есть) и заполните переменные окружения:

- параметры подключения к PostgreSQL (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`)
- настройки Django (`SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`)
- настройки Redis / Celery (`CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`)

### 2. Запуск одной командой через Docker Compose

```bash
docker compose up -d --build
```

### 3. После запуска сервисы будут доступны:
После запуска сервисы будут доступны:
Приложение через Nginx PostgreSQL, Redis, web, celery и celery_beat — в общей сети Docker Compose.

Посмотреть логи контейнеров:
```bash
docker compose logs -f
```

Остановить и удалить контейнеры:
```bash
docker compose down
```

## CI/CD и деплой на сервер (GitHub Actions)

### Подготовка удалённого сервера

1. Установите на сервер Docker и Docker Compose и убедитесь, что пользователь, от имени которого идёт деплой, имеет права на запуск Docker-команд.
2. Подготовьте директорию проекта на сервере (например, ~/projects/Coursework_5) и разместите там рабочий .env с продакшен-настройками 
(DEBUG=False, явный ALLOWED_HOSTS, учётные данные БД и сервисов).
3. Настройте SSH-доступ с GitHub Actions на сервер 
(добавьте приватный SSH-ключ и параметры подключения в Settings -> Secrets and variables -> Actions репозитория на GitHub).

### Как работает pipeline
При пуше или открытии Pull Request в целевую ветку GitHub Actions:
1. Запускает проверку качества кода (линтер / форматтер) и автотесты проекта.
2. Проверяет сборку Docker-образов.
3. При успешных проверках подключается по SSH к серверу, обновляет код/конфигурацию в директории проекта, пересобирает образы и перезапускает контейнеры через docker compose.