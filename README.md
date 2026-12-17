# Forthmark

Idea and step-tracking web application built with Laravel 13, Blade, Alpine.js, and PostgreSQL.

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-3-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=black)
![Pest](https://img.shields.io/badge/Pest-4-F28D1A?style=flat-square)

## Features

- Authenticated idea CRUD (`IdeaController`) with status tracking (`IdeaStatus`) and image uploads
- Step completion tracking per idea (`StepController`)
- Policy-based authorization (`IdeaPolicy`), profile updates, and email-change notifications
- S3-compatible asset storage via Flysystem and Pest browser/feature test suite

## Structure

```text
├── app/
│   ├── Actions/       # CreateIdea, UpdateIdea
│   ├── Http/          # Controllers and FormRequests
│   ├── Models/        # User, Idea, Step
│   ├── Notifications/ # EmailChanged
│   └── Policies/      # IdeaPolicy
├── database/          # Migrations, factories, seeders
├── resources/         # Blade views, CSS, JS
├── routes/            # web.php route definitions
└── tests/             # Pest test suite
```

## Setup

```bash
composer run setup
composer run dev
```

Configure `.env` from `.env.example` (set `DATABASE_URL` / `DB_*` and `AWS_*` if using S3). Run tests with:

```bash
composer test
```
