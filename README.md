# 🐳 Docker Exercise — Borderless Hospital Appointment System

This is a **DevOps learning exercise** from the **Borderless Tech Academy**.

The application (frontend, backend, and database) was already provided. My job was to **containerize it using Docker** by writing all the configuration files from scratch.

---

## 🎯 What I Did

I wrote these 4 files myself:

| File | What it does |
|---|---|
| `backend/Dockerfile` | Packages the Java Spring Boot app into a container using a multi-stage build |
| `frontend/Dockerfile` | Builds the React app and serves it with Nginx using a multi-stage build |
| `frontend/nginx.conf` | Configures Nginx to serve React and proxy API calls to the backend |
| `docker-compose.yml` | Connects all 3 services (frontend, backend, database) together |

---

## 🛠️ App Stack

| Layer | Technology |
|---|---|
| Frontend | React + Nginx |
| Backend | Java 17 + Spring Boot 3.2 |
| Database | PostgreSQL 15 |

---

## 💡 What I Learned

- How to write multi-stage Dockerfiles to keep image sizes small
- How Docker Compose connects multiple containers together
- How service names work as hostnames inside Docker networks
- How Nginx acts as a reverse proxy for API calls
- How health checks and `depends_on` prevent startup failures
- How named volumes keep database data persistent

---

## ▶️ How to Run It

```bash
git clone https://github.com/johntoby/borderless-hospital-appointment-system.git
cd borderless-hospital-appointment-system
docker-compose up --build
```

Then open: **http://localhost:3000**

---

Built as part of the Borderless Tech Academy DevOps programme — April 2026.
