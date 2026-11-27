# Survey App

A small survey application built with Laravel 9 and Vue 2. Users register and answer a multi-step questionnaire. Admins manage the questions and their answer options, see who has not answered yet, and view per-question results as bar charts.

Built on the [Laravel](https://laravel.com) 9 application skeleton (MIT).

## Features

- Registration and login through Vue components that post to JSON endpoints
- Two-step survey form (`Survey.vue`, `Step1.vue`, `Step2.vue`) with client-side validation. Each user's answers are stored in `user_answers`
- Admin-only pages, controlled by the `is_admin` flag on `users`:
  - create, edit and delete questions with weighted ordering and their answer options
  - list of pending users who have not submitted the survey
- Statistics page per question, drawn with Chart.js (`vue-chartjs` bar chart)

## Stack

- PHP 8, Laravel 9, MySQL 8
- Vue 2.7, Chart.js 4, Laravel Mix
- Docker Compose setup: PHP-FPM app, MySQL and Nginx (`docker-compose.yml`, `Dockerfile`, `docker-compose/`)

## Getting started (Docker)

```bash
cp .env.example .env              # set DB_DATABASE, DB_USERNAME, DB_PASSWORD
docker-compose up -d
docker-compose exec app composer install
docker-compose exec app php artisan key:generate
docker-compose exec app php artisan migrate
npm install && npm run dev
```

The app is served on http://localhost:8000. To make a user an admin, set `is_admin = 1` on their row in `users`.

On first start MySQL loads `docker-compose/mysql/init_db.sql`, which creates a local admin user `admin@example.com` with the password `password`. It is for local development only: change it, or remove that row, before deploying anywhere.

## Data model

- `questions` (question, weight)
- `answers` (answer options per question, with a `correct_answer` flag)
- `user_answers` (question_id, user_id, answer_id)

## Project structure

```
app/Http/Controllers/UserController.php   auth, survey submit, statistics, question CRUD
app/Models/                               Question, Answer, UserAnswer, User
resources/js/components/                  Login, Register, Survey, Step1, Step2, Statistic
resources/views/                          Blade pages for each screen
```
