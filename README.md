# Лабораторна робота № 1. Розгортання застосунку в AWS

## Застосунок

REST API на FastAPI приймає назви об’єктів і зберігає їх у PostgreSQL. Запит `POST /items` створює запис, `GET /items` повертає список записів, а `GET /health` перевіряє стан сервісу.

Для локального запуску API та PostgreSQL використано Docker Compose. В AWS запити надходять через Application Load Balancer до контейнера в Amazon ECS Fargate. База даних працює в Amazon RDS. GitHub Actions збирає образ, публікує його в Amazon ECR та оновлює сервіс ECS.

## Публічна адреса API

Під час розгортання 18 жовтня 2026 року API мав адресу `http://cloud-lab1-alb-297340645.eu-north-1.elb.amazonaws.com`. Після нового розгортання адресу можна отримати командою `terraform -chdir=terraform output -raw api_url`.

## Локальний запуск

З кореня проєкту виконайте команду `docker compose up -d --build`. Документація API доступна за адресою [http://localhost:8080/docs](http://localhost:8080/docs).

## Структура проєкту

- [app/main.py](app/main.py) містить обробники запитів і SQL-запити до PostgreSQL.
- [requirements.txt](requirements.txt) містить залежності застосунку.
- [Dockerfile](Dockerfile) описує збирання образу API.
- [compose.yaml](compose.yaml) задає локальні сервіси API та PostgreSQL і том для даних.
- [terraform/](terraform/) містить конфігурацію мережі, балансувальника, ECS, ECR та RDS.
- [.github/workflows/deploy.yml](.github/workflows/deploy.yml) описує автоматичне розгортання через GitHub Actions.
