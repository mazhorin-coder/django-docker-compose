# Корпоративный портал сотрудников и рабочих мест

Веб-приложение и REST API на Django и Django REST Framework для учёта сотрудников, их навыков и распределения рабочих мест.

## Запуск через Docker

1. Перейти в корневую директорию проекта (где расположен `docker-compose.yml`).
2. Запустить сборку и старт контейнеров (приложение + PostgreSQL):
   ```bash
   docker-compose up --build
   ```
3. При необходимости создать суперпользователя в новом окне терминала:
   ```bash
   docker-compose exec web python manage.py createsuperuser
   ```
4. Сервисы будут доступны по адресам:
   * Сайт: `http://127.0.0.1:8000/`
   * Админ-панель: `http://127.0.0.1:8000/admin/`
   * REST API: `http://127.0.0.1:8000/api/`
   * Документация Swagger: `http://127.0.0.1:8000/api/docs/`

## Локальный запуск без Docker

1. Создать и активировать виртуальное окружение, установить зависимости:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Применить миграции и запустить сервер:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
