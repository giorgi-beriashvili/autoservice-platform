<h1 align="center">🚗 autoservice-platform</h1>

<p align="center">
  <b>A booking API for car service centers.</b><br>
  Owners publish services, clients find them and see free time slots.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Django-REST_Framework-092E20?logo=django&logoColor=white" alt="Django REST Framework">
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white" alt="pytest">
</p>


[Swagger UI](docs/swagger.png)

---

## 💡 Why this project

Booking a car service is surprisingly painful: endless phone calls, messy spreadsheets, double bookings and schedules nobody trusts. Many people simply give up.

This project turns that chaos into a structured flow. Each service center owner manages their own services and masters, and customers can browse services and see when a master is actually free.

> 🎓 This is a learning project built step by step for my portfolio. Known gaps are listed honestly in the Roadmap below.

## ✨ Features

- 🔐 **JWT authentication** with access and refresh tokens
- 👥 **Three roles:** owner, client, master (owner and client are functional so far)
- 🛠 **Services:** public catalog with filtering, search, ordering and pagination
- 🛡 **Role-based permissions:** only an owner can create, edit or delete services, and only their own
- 🏢 **Multi-tenancy (partial):** an owner sees only their own services
- 📅 **Bookings:** overlap detection, no booking in the past, automatic end time and price, cancellation blocked less than 2 hours before the start
- ⏱ **Free slots endpoint:** available time windows for a master on a given date
- 📖 **Interactive API docs** (Swagger UI)
- 🐳 **Dockerized** with PostgreSQL

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, Django, Django REST Framework |
| Auth | djangorestframework-simplejwt |
| Database | PostgreSQL |
| API docs | drf-spectacular (Swagger UI) |
| Testing | pytest, pytest-django |
| Infrastructure | Docker, Docker Compose |

## 🚀 Quick start

**Requirements:** Docker and Docker Compose.

```bash
# 1. Clone the repository and enter the backend folder
git clone https://github.com/giorgi-beriashvili/autoservice-platform.git
cd autoservice-platform/backend

# 2. Create your environment file
cp .env.example .env          # Windows cmd: copy .env.example .env

# 3. Generate a secret key and paste it into .env after SECRET_KEY=
python -c "import secrets; print(secrets.token_urlsafe(50))"

# 4. Start the containers
docker compose up --build

# 5. In a second terminal: create tables and an admin user
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

- API: http://localhost:8000/api/
- Swagger docs: http://localhost:8000/api/docs/
- Admin panel: http://localhost:8000/admin/

> ⚠️ Passwords in `docker-compose.yml` are development-only values.

### Create demo data

There is no registration endpoint yet, so roles are assigned in the admin panel:

1. Log in to `/admin/` with your superuser.
2. Create a user and set the `role` of their **Profile** to `owner`.
3. Create an **Autoservice** whose owner is that user.
4. Create a second user with the `client` role.
5. Get tokens with `POST /api/token/` and send them as `Authorization: Bearer <access_token>`.

## 🔑 Roles and permissions

| Action | Anonymous | Client | Owner |
|---|:---:|:---:|:---:|
| View services | ✅ | ✅ | ✅ (own only) |
| Create / edit / delete services | ❌ 401 | ❌ 403 | ✅ (own only) |

## 🔌 API overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/token/` | Get access and refresh tokens |
| POST | `/api/token/refresh/` | Refresh the access token |
| GET / POST | `/api/services/` | List or create services |
| GET / PUT / PATCH / DELETE | `/api/services/{id}/` | Service details |
| GET | `/api/masters/` | List masters |
| GET / POST | `/api/bookings/` | List or create bookings |
| GET | `/api/bookings/slots/?master_id=&service_id=&date=` | Free time slots |

Full interactive documentation: `/api/docs/`

## 🧪 Running tests

```bash
docker compose exec web pytest
```

## 🗺 Roadmap

- [x] Services CRUD with filtering, search and pagination
- [x] JWT authentication
- [x] Permission class for services
- [x] Booking overlap and past-date validation
- [x] `SECRET_KEY` moved to environment variables
- [ ] Fix booking creation by a client (in progress)
- [ ] Data isolation between service centers for masters and bookings
- [ ] Race-condition-safe booking (transaction + row locking)
- [ ] Permission tests (client gets 403, owner cannot touch foreign data)
- [ ] Registration endpoint
- [ ] Move `DEBUG` and `ALLOWED_HOSTS` to environment variables
- [ ] Define what the master role can do
- [ ] React frontend

## 📝 What I learned

Designing permissions as a separate class instead of checks inside views, the difference between 401 and 403, why secrets never belong in a public repository, and how to reason about overlapping time intervals.
