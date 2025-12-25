# 🐾 Animal Shelter API

REST API для управления приютом животных, построенное на FastAPI.

## 📋 Возможности

- 🔐 JWT аутентификация
- 👤 Регистрация и авторизация пользователей
- 🐕 CRUD операции для животных
- 📊 База данных SQLite/PostgreSQL
- 📝 Автоматическая документация API (Swagger/ReDoc)

## 🚀 Деплой на Render.com

### Способ 1: Автоматический деплой (рекомендуется)

1. Создайте репозиторий на GitHub и загрузите код
2. Зайдите на [Render.com](https://render.com)
3. Нажмите **"New +"** → **"Blueprint"**
4. Подключите ваш GitHub репозиторий
5. Render автоматически обнаружит `render.yaml` и создаст сервисы

### Способ 2: Ручная настройка

1. Зайдите на [Render.com](https://render.com) и создайте аккаунт
2. Нажмите **"New +"** → **"Web Service"**
3. Подключите GitHub репозиторий
4. Настройте параметры:
   - **Name:** `animal-shelter-api`
   - **Environment:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - **Plan:** `Free`

5. Добавьте переменные окружения:
   - `SECRET_KEY` - сгенерируйте случайную строку
   - `DATABASE_URL` - URL базы данных PostgreSQL (опционально)

6. Нажмите **"Create Web Service"**

## 🔧 Локальная разработка

### Установка зависимостей

```bash
python -m venv venv
source venv/bin/activate  # На Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Запуск сервера

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8002
```

Сервер будет доступен по адресу: http://localhost:8002

## 📚 Документация API

После запуска сервера доступна документация:

- **Swagger UI:** http://localhost:8002/docs
- **ReDoc:** http://localhost:8002/redoc

## 🔑 Endpoints

### Аутентификация
- `POST /register` - Регистрация нового пользователя
- `POST /token` - Получение токена доступа
- `GET /users/me` - Получение информации о текущем пользователе

### Животные
- `GET /animals` - Список всех животных (публичный)
- `GET /animals/{id}` - Получить животное по ID (публичный)
- `POST /animals` - Создать животное (требуется авторизация)
- `PUT /animals/{id}` - Обновить животное (требуется авторизация)
- `DELETE /animals/{id}` - Удалить животное (требуется авторизация)

## 🔐 Безопасность

- Пароли хешируются с помощью bcrypt
- JWT токены для аутентификации
- Защищенные эндпоинты требуют валидный токен

## 🛠 Технологии

- **FastAPI** - веб-фреймворк
- **SQLAlchemy** - ORM для работы с базой данных
- **Pydantic** - валидация данных
- **Uvicorn** - ASGI сервер
- **PassLib** - хеширование паролей
- **Python-JOSE** - JWT токены

## 📝 Лицензия

MIT License
