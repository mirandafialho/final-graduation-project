# Service Desk – Final Graduation Project

A web application for managing a service desk: customers open tickets, the team works them by department, and each service has its own SLA. I built it as my final graduation project and kept working on it from May 2022 to November 2023.

## What it does

- **Tickets:** create, update, assign and close tickets (`open`, `working`, `closed`), each linked to a customer, a department and a service from the catalogue.
- **Service catalogue and SLAs:** every service has a service level agreement with response and resolution times, a priority (`critical`, `urgent`, `normal`) and an availability window (`24x7` or `8x5`).
- **Departments:** users can belong to more than one department, with one set as their current department.
- **Customers and ticket reports:** manage customers and log progress reports on each ticket.
- **Service desk board:** a board view in the web app to follow tickets at a glance.

## Stack

| Part | Technology |
|------|------------|
| API | PHP 8, Laravel 9, Laravel Passport (token auth) |
| Web app | Vue 3, Vue Router, Axios, Tailwind CSS |
| Database | PostgreSQL 13 |
| Local setup | Docker Compose, Nginx as reverse proxy |

## Project structure

```
final-graduation-project-api/   Laravel REST API
final-graduation-project-web/   Vue 3 single-page app
docker/                         Nginx config and PHP Dockerfile
docker-compose.yml              Backend, frontend, database and Nginx
```

## API overview

All routes are under `/api`. `POST /login` and `POST /register` are public; everything else needs a Bearer token.

| Resource | Endpoints |
|----------|-----------|
| Tickets | `GET/POST /tickets`, `GET/PUT/DELETE /tickets/{id}` |
| Customers | `GET/POST /customers`, `GET/PUT/DELETE /customers/{id}` |
| Departments | `GET/POST /departments`, `GET/PUT/DELETE /departments/{id}` |
| Service catalogue | `GET/POST /service-catalogues`, `GET/PUT/DELETE /service-catalogues/{id}` |
| SLAs | `GET/POST /service-level-agreements`, `GET/PUT/DELETE /service-level-agreements/{id}` |
| Reports | `GET/POST /reports`, `GET/PUT/DELETE /reports/{id}` |
| Auth | `POST /logout`, `GET /user` |

## Running it locally

You need Docker and Docker Compose.

1. Create the API environment file and point it at the Postgres container:

   ```bash
   cp final-graduation-project-api/.env.example final-graduation-project-api/.env
   ```

   Then set these values in `final-graduation-project-api/.env`:

   ```
   DB_CONNECTION=pgsql
   DB_HOST=db
   DB_PORT=5432
   DB_DATABASE=final-graduation-project
   DB_USERNAME=postgres
   DB_PASSWORD=postgres
   ```

2. Start the containers:

   ```bash
   docker compose up -d --build
   ```

3. Prepare the API:

   ```bash
   docker compose exec backend php /srv/artisan key:generate
   docker compose exec backend php /srv/artisan migrate
   docker compose exec backend php /srv/artisan passport:install
   ```

4. Open the web app at http://front.localhost. The API answers at http://back.localhost/api.

## What I would improve next

- Add feature tests for the ticket and SLA flows.
- Calculate SLA deadlines automatically from the service's response and resolution times.
- Notify the assigned department when a ticket is opened or changes status.
