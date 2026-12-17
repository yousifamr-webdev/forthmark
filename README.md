# Forthmark

Idea and step-tracking web application built with Laravel 13, Blade, Alpine.js, Tailwind CSS, and PostgreSQL.

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-3-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=black)
![Pest](https://img.shields.io/badge/Pest-4-F28D1A?style=flat-square)

## Architecture & Domain Model

- **Authentication & Authorization**:
  - Session-based auth via `RegisteredUserController` and `SessionsController` (`/register`, `/login`, `/logout`).
  - All `/ideas*`, `/steps/*`, and `/profile` routes require `auth` middleware; idea mutations are gated by `App\Policies\IdeaPolicy`.
  - `ProfileController` dispatches `App\Notifications\EmailChanged` when a user updates their email.
- **Core Entities (`app/Models/`)**:
  - `User` -> `hasMany(Idea)`
  - `Idea` -> `belongsTo(User)`, `hasMany(Step)`. Casts `links` as `AsArrayObject`, `status` as `App\IdeaStatus` enum, and exposes a `formattedDescription` attribute that renders Markdown (`str()->markdown()`).
  - `Step` -> `belongsTo(Idea)`, toggled/updated via `StepController`.
- **Actions Pattern (`app/Actions/`)**:
  - `CreateIdea` and `UpdateIdea` encapsulate idea persistence and image/step handling outside controllers.
- **Conventions / Gotchas**:
  - `App\IdeaStatus` enum values are `'pending'`, `'IN_PROGRESS'` *(uppercase)*, and `'completed'`. Default status on new `Idea` models is `'pending'`.
  - Default `.env.example` targets `DB_CONNECTION=pgsql` (`DATABASE_URL` / Neon), with Flysystem S3 support (`league/flysystem-aws-s3-v3`) configured via `AWS_*` env vars.

## Routes (`routes/web.php`)

- `GET /` -> redirects to `/ideas`
- **Ideas (`auth`)**: `GET /ideas`, `POST /ideas`, `GET /ideas/{idea}`, `PATCH /ideas/{idea}`, `DELETE /ideas/{idea}`, `DELETE /ideas/{idea}/image`
- **Steps (`auth`)**: `PATCH /steps/{step}`
- **Profile (`auth`)**: `GET /profile`, `PATCH /profile`
- **Auth (`guest` / `auth`)**: `GET|POST /register`, `GET|POST /login`, `POST /logout`

## Structure

```text
├── app/
│   ├── Actions/           # CreateIdea, UpdateIdea
│   ├── Http/
│   │   ├── Controllers/   # Idea, IdeaImage, Step, Profile, RegisteredUser, Sessions
│   │   └── Requests/      # IdeaRequest validation
│   ├── Models/            # User, Idea, Step
│   ├── Notifications/     # EmailChanged
│   ├── Policies/          # IdeaPolicy
│   └── IdeaStatus.php     # Backed string enum
├── database/              # Migrations (users, cache, jobs, ideas, steps), factories, seeders
├── resources/             # Blade templates, Tailwind CSS, Alpine.js
├── routes/web.php         # All web routes
└── tests/                 # Pest 4 feature & browser tests
```

## Setup & Commands

```bash
composer run setup   # Installs PHP + JS deps, copies .env, generates key, runs migrations, builds assets
composer run dev     # Runs php artisan serve, queue:listen, and Vite dev server concurrently
composer test        # Clears config cache and runs Pest test suite
```
