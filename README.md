# MP-Analytics Starter (Django + DRF + JWT + React + Vite + Docker)

## Быстрый старт (Docker Compose dev)
```bash
cd ops
cp .env.example .env
docker compose -f docker-compose.dev.yml up --build
```
После старта:
- Backend: http://localhost:8000/api/
- Frontend: http://localhost:5173

Создать суперпользователя:
```bash
docker compose -f docker-compose.dev.yml exec backend python manage.py createsuperuser --email admin@example.com
```

## Локальный старт без докера
### Backend
```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# подготовьте Postgres и переменные окружения (см. ops/.env.example)
python manage.py migrate
python manage.py runserver
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Что уже реализовано
- Пользователи: регистрация, вход (JWT), /auth/me, сброс пароля (консольная почта в dev).
- React формы: login/registration/reset.
- Готов к расширению под модули Stores, Products, Dashboard, Competitors.
