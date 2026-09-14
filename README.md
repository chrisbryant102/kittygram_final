# Kittygram

[![Main Kittygram Workflow](https://github.com/chrisbryant102/kittygram_final/actions/workflows/main.yml/badge.svg)](https://github.com/chrisbryant102/kittygram_final/actions/workflows/main.yml)

Kittygram — социальная сеть для любителей кошек. Пользователи могут регистрироваться, добавлять своих питомцев с фотографией, указывать имя, дату рождения, окрас и достижения каждого кота.

## Функциональность

- Регистрация и аутентификация пользователей
- Добавление, редактирование и удаление профилей питомцев
- Загрузка фотографий питомцев
- Просмотр профилей других пользователей и их питомцев
- REST API для работы с данными

## Стек технологий

- Python 3.12, Django 5.1, Django REST Framework
- React (frontend)
- PostgreSQL
- Docker, Docker Compose
- Nginx
- GitHub Actions (CI/CD)

## Автор

chrisbryant102

## Как развернуть проект локально

1. Клонируйте репозиторий:
```bash
git clone https://github.com/chrisbryant102/kittygram_final.git
cd kittygram_final
```

2. Создайте файл `.env` в корне проекта (см. раздел "Переменные окружения" ниже).

3. Соберите и запустите контейнеры:
```bash
docker compose up --build
```

4. Примените миграции и соберите статику:
```bash
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic
docker compose exec backend cp -r /app/collected_static/. /backend_static/
```

5. Создайте суперпользователя (при необходимости):
```bash
docker compose exec backend python manage.py createsuperuser
```

6. Проект будет доступен по адресу: `http://localhost:9000/`

## Переменные окружения

Создайте файл `.env` в корне проекта со следующими переменными (пример — в файле `.env.example`):
```
POSTGRES_USER=django_user
POSTGRES_PASSWORD=mysecretpassword
POSTGRES_DB=django
DB_HOST=db
DB_PORT=5432
ALLOWED_HOSTS=localhost,127.0.0.1
```

## CI/CD

Проект настроен на автоматическое тестирование и деплой через GitHub Actions:
- при пуше в любую ветку запускаются тесты бэкенда (flake8, Django tests) и фронтенда;
- при пуше в ветку main, после успешного прохождения тестов, собираются и публикуются Docker-образы на Docker Hub, после чего происходит автоматический деплой на боевой сервер;
- по завершении деплоя в Telegram приходит уведомление об успешном обновлении проекта.
