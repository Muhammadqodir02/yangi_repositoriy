# My App — Talabalar ro'yxati

![CI](https://github.com/Muhammadqodir02/my-app/actions/workflows/ci.yml/badge.svg)

Talabalar ro'yxati uchun kichik REST API (Flask). Loyiha Git, GitHub Actions
va Docker yordamida CI/CD quvuri bilan jihozlangan.

## Talablar

- Python 3.11 yoki undan yangi versiyasi
- Git 2.40+, Docker 24+ (ixtiyoriy)

## Ishga tushirish

    python -m venv .venv
    .venv\Scripts\activate        # Linux/macOS: source .venv/bin/activate
    pip install -r requirements.txt
    copy .env.example .env         # Linux/macOS: cp .env.example .env
    python -m src.app

## Testlar

    pip install pytest pytest-cov ruff
    ruff check src tests
    pytest

## Docker

    docker build -t my-app .
    docker run --env-file .env -p 8000:8000 my-app

## Foydalanish misoli

    curl http://localhost:8000/health
    {
      "env": "development",
      "status": "ok"
    }

    curl -X POST -H "Content-Type: application/json" \
         -d '{"name": "Ali", "group": "101"}' http://localhost:8000/students
    {
      "group": "101",
      "id": 1,
      "name": "Ali"
    }

## CI/CD

- `ci.yml` — har bir push va Pull Request'da lint va testlar
- `docker.yml` — mainga push yoki `v*` tegida obraz GHCR'ga yuklanadi
- `deploy.yml` — avval staging, tasdiqdan keyin production'ga joriy etish
- `release.yml` — `vX.Y.Z` tegida GitHub Release yaratiladi

## Muallif

Muhammadqodir Muhammadaliyev, Dasturiy injiniring
