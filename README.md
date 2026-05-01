# Blog API

Django REST API with real-time notifications via WebSocket and SSE, async statistics, and background task processing via Celery.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Django 6.0.1 (ASGI via Daphne) |
| API | Django REST Framework 3.16.1 |
| Real-time | Django Channels 4.3.2 (WebSocket + SSE) |
| Auth | djangorestframework-simplejwt 5.5.1 |
| Task Queue | Celery 5.6.3 + Redis |
| Cache | Redis (django-redis) |
| Docs | drf-spectacular 0.29.0 (OpenAPI 3.0) |
| Reverse Proxy | nginx |
| Containerization | Docker & Docker Compose |

## Services

| Service | Port (host) | Description |
|---|---|---|
| nginx | 80 | Reverse proxy, static/media serving |
| web (Daphne) | internal only | Django ASGI server |
| redis | 6380 | Cache & Celery broker |
| celery_worker | — | Background task processor |
| celery_beat | — | Periodic task scheduler |
| flower | 5555 | Celery monitoring dashboard |

## Quick Start

### Prerequisites

- Docker and Docker Compose

### Setup & Run

```bash
# 1. Clone the repository
git clone <repo-url>
cd blog_api_hw4

# 2. Configure environment
cp settings/.env.example settings/.env
# Edit settings/.env as needed

# 3. Start all services
docker compose up --build
```

The application is served by nginx at `http://localhost` (port 80).  
Port 8000 is not exposed to the host — all traffic goes through nginx.

## Environment Variables

Copy `settings/.env.example` to `settings/.env` and set the following:

```env
BLOG_ENV_ID=local
BLOG_SECRET_KEY=<your-secret-key>
BLOG_DEBUG=True
BLOG_ALLOWED_HOSTS=localhost,127.0.0.1

BLOG_DATABASE_NAME=data/db.sqlite3

REDIS_HOST=redis
REDIS_PORT=6379
REDIS_CELERY_DB=1
REDIS_DB=2
BLOG_REDIS_URL=redis://redis:6379/0
BLOG_CELERY_BROKER_URL=redis://redis:6379/1

BLOG_EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend

BLOG_FLOWER_USER=admin
BLOG_FLOWER_PASSWORD=changeme

CELERY_BEAT_SCHEDULE_FILENAME=data/celerybeat-schedule
```

## Architecture

```
Browser / curl
      │ http://localhost/...
      ▼
┌─────────────┐
│    nginx    │  :80 → host
└──────┬──────┘
       │  proxy_pass http://web:8000
       ▼
┌─────────────┐
│   daphne    │  :8000, internal only
│  (web svc)  │
└─────────────┘
       │
   redis, celery_worker, celery_beat, flower
```

- **Static files** (`/static/`) — served directly by nginx from the `static` volume, 30-day cache.
- **Media files** (`/media/`) — served directly by nginx from the `media` volume.
- **WebSocket** (`/ws/`) — proxied through nginx with `Upgrade`/`Connection` headers, 1h read timeout.
- **Client max body size**: 25 MB.

## API Documentation

- **Swagger UI**: `http://localhost/api/docs/`
- **ReDoc**: `http://localhost/api/redoc/`
- **OpenAPI Schema**: `http://localhost/api/schema/`

## API Reference

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register/` | Register a new user |
| `POST` | `/api/auth/token/` | Login — obtain JWT access & refresh tokens |
| `POST` | `/api/auth/token/refresh/` | Refresh access token |

Include the token in requests:

```
Authorization: Bearer <access_token>
```

### Posts

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/posts/` | No | List published posts (paginated, cached 60s) |
| `POST` | `/api/posts/` | Yes | Create a post (rate limited: 20/min) |
| `GET` | `/api/posts/{slug}/` | No | Retrieve a single post |
| `PATCH` | `/api/posts/{slug}/` | Yes (owner) | Update a post |
| `DELETE` | `/api/posts/{slug}/` | Yes (owner) | Delete a post |
| `GET` | `/api/posts/stream/` | No | SSE stream — real-time post publication events |

### Comments

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/posts/{slug}/comments/` | No | List comments for a post |
| `POST` | `/api/posts/{slug}/comments/` | Yes | Add a comment |
| `GET` | `/api/comments/` | No | List all comments |

### Notifications

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/notifications/` | Yes | List user notifications (paginated) |
| `GET` | `/api/notifications/count/` | Yes | Unread notification count |

### Stats

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/stats/` | Blog stats + current exchange rates + local time (async, concurrent) |

### WebSocket

```
ws://localhost/ws/posts/{slug}/comments/?token=<access_token>
```

Receive real-time comment events for a post. Emits `comment_message` event type.

## Data Models

**Post** — `title`, `slug`, `body`, `author`, `category`, `tags`, `status` (draft / published / scheduled), `publish_at`

**Comment** — `post`, `author`, `body`, `created_at`

**User** — custom user model with `email`, `preferred_language` (en/ru/kk), `preferred_timezone`, `avatar`

**Notification** — `recipient`, `comment`, `is_read`

## Background Tasks (Celery)

| Task | Schedule | Description |
|---|---|---|
| `publish_scheduled_posts` | Every 60 seconds | Publishes posts whose `publish_at` has passed; triggers SSE on Redis |
| `generate_daily_stats` | Daily at midnight | Logs 24h blog statistics |
| `clear_expired_notifications` | Daily at 03:00 | Deletes notifications older than 30 days |
| `invalidate_posts_list_cache` | On demand | Clears cached posts list after mutations |
| `process_new_comment` | On demand | Creates notification and broadcasts via WebSocket |

Flower dashboard: `http://localhost:5555` (credentials from `.env`)

## Verification

Run these after `docker compose up --build`:

```bash
# nginx is the entry point
curl -I http://localhost/admin/login/
# → Server: nginx/1.27...

# Static files served by nginx with cache header
curl -I http://localhost/static/admin/css/base.css
# → Cache-Control: max-age=2592000

# API returns JSON
curl http://localhost/api/posts/

# Port 8000 is not reachable from the host
curl http://localhost:8000/
# → curl: (7) Failed to connect to localhost port 8000

# Stopping web produces 502 (not connection refused)
docker compose stop web
curl -I http://localhost/api/posts/
# → HTTP/1.1 502 Bad Gateway  Server: nginx/1.27...
docker compose start web
```
