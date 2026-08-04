# PWD Online Application System

A web-based **Persons with Disability (PWD) Online Application System** that streamlines the application, verification, approval, and management of PWD IDs.

---

# Prerequisites

Before running the project, make sure you have installed:

- Docker Desktop
- Docker Compose (included with Docker Desktop)
- Git

---

# Clone the Repository

```bash
git clone https://github.com/Danny4122/PWD-Application-System.git
cd PWD-Application-System
```

---

# Configure Environment

If needed, update the database credentials inside:

```
config/db.php
```

Example:

```php
$host = "postgres";
$port = "5432";
$dbname = "pwd_application";
$user = "postgres";
$password = "your_password";
```

> **Note:** When using Docker Compose, the database host is usually the service name (e.g., `postgres`), **not** `localhost`.

---

# Build and Start the Containers

Run:

```bash
docker compose up --build
```

or, for older Docker versions:

```bash
docker-compose up --build
```

To run the containers in the background:

```bash
docker compose up -d --build
```

---

# Verify Running Containers

Check that both containers are running:

```bash
docker ps
```

Example:

```
pwd_php
pwd_postgres
```

---

# Database Setup

If the database has not been created yet, connect to PostgreSQL:

```bash
docker exec -it pwd_postgres psql -U postgres
```

Create the database:

```sql
CREATE DATABASE pwd_application;
```

Exit:

```sql
\q
```

If you have a SQL backup:

```bash
docker exec -i pwd_postgres psql -U postgres pwd_application < database.sql
```

---

# Access the Application

Open your browser and visit:

```
http://localhost:8080
```

or whichever port is defined in your `docker-compose.yml`.

---

# Default Docker Ports

| Service | Port |
|----------|------|
| PHP / Apache | 8080 |
| PostgreSQL | 5432 (or the mapped port in docker-compose.yml) |

---

# Stopping the Project

```bash
docker compose down
```

To remove all containers, networks, and volumes:

```bash
docker compose down -v
```

---

# Folder Structure

```
PWD-Application-System/
│
├── applicant/
├── admin/
├── cho/
├── assets/
├── config/
├── uploads/
├── docker/
├── docker-compose.yml
├── Dockerfile
└── README.md
```

---

# Technologies Used

- PHP 8.2
- PostgreSQL 17
- Apache
- Docker
- Docker Compose
- Bootstrap 5
- JavaScript

---

# Troubleshooting

### Container won't start

Rebuild the containers:

```bash
docker compose up --build
```

---

### Database connection failed

Check that the PostgreSQL container is running:

```bash
docker ps
```

Also verify the credentials in `config/db.php`.

---

### View container logs

PHP:

```bash
docker logs pwd_php
```

PostgreSQL:

```bash
docker logs pwd_postgres
```

---

# Shutting Down

```bash
docker compose down
```
