# Library Catalog API

Асинхронный REST API для управления библиотечным каталогом. Проект реализован на FastAPI, SQLAlchemy 2.x (async), Alembic, PostgreSQL. Репозитории и сервисы разделены по слоям; интеграция с Open Library API.

## Стек
- Python 3.14
- FastAPI
- SQLAlchemy 2.x (async)
- asyncpg
- Alembic
- httpx
- Pydantic / pydantic-settings
- Uvicorn

## Структура
- `src/library_catalog/api` — HTTP слой (роутеры, схемы, зависимости)
- `src/library_catalog/domain` — доменный слой (сервисы, мапперы, исключения)
- `src/library_catalog/data` — слой данных (модели, репозитории)
- `src/library_catalog/external` — внешние интеграции (Open Library)
- `src/library_catalog/core` — конфиг, БД, логирование, исключения
- `alembic` — миграции
- `tests` — тесты (unit, integration)

## Быстрый старт

1) Настройте окружение

Создайте файл `.env` на основе `.env.example`:

```
ENVIRONMENT=development
DEBUG=true
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/library_catalog
CORS_ORIGINS=["*"]
OPENLIBRARY_BASE_URL=https://openlibrary.org
OPENLIBRARY_TIMEOUT=10.0
```

2) Запустите PostgreSQL через Docker

```zsh
docker-compose up -d postgres
```

3) Установите зависимости и примените миграции

```zsh
python -m venv .venv
source .venv/bin/activate
pip install -e .
# убедитесь, что нет sync драйвера:
pip uninstall -y psycopg2 psycopg2-binary || true
pip install asyncpg greenlet
alembic upgrade head
```

4) Запустите API

```zsh
uvicorn src.library_catalog.main:app --reload
```

Открыть Swagger: http://localhost:8000/docs

## Миграции
- Создать миграцию:
```zsh
alembic revision --autogenerate -m "Create books table"
```
- Применить:
```zsh
alembic upgrade head
```

Alembic настроен на синхронный DSN при миграциях (убран `+asyncpg` в `alembic/env.py`).

## Архитектура и DI
- DI реализован в `api/dependencies.py`: `get_db`, репозитории, сервисы, клиенты.
- Repository Pattern: базовый репозиторий + `BookRepository`.
- 4 слоя строго разделены; роутеры тонкие.

## Валидация и схемы
- Pydantic-схемы с валидаторами и примерами.
- UUID используется как PK, индексы на фильтруемых полях.

## Тесты
- Интеграционный тест Open Library: `tests/integration/openlibrary.py`.
- Health check: `/api/v1/health/`.
- Запуск тестов:
```zsh
pytest -q
```
