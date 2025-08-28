# URL Shortener (Spring Boot + React)

A simple, production-style URL shortening service with a Spring Boot backend and a React single-page frontend.  
This repository contains two main components: `url-shortener-sb` (Spring Boot backend) and `url-shortener-react` (React frontend). :contentReference[oaicite:1]{index=1}


## Features
- Create short URLs that redirect to original long URLs.  
- Persistent storage of URL mappings and basic metadata (creation time, click counts).  
- Collision-safe short-code generation.  
- Basic analytics / click tracking endpoints (click counts, timestamps).  
- Simple React UI to shorten URLs and view usage stats.


## Tech stack
- **Backend:** Java + Spring Boot (REST API)  
- **Frontend:** React (create-react-app / SPA)  
- **Storage:** Relational DB (MySQL / PostgreSQL / H2 — configurable)  
- **Build tools:** Maven (backend), npm / yarn (frontend)  
- Optional: Docker for containerized deployment.


## Repository layout
```

/ (repo root)
├─ url-shortener-sb/        # Spring Boot backend (API, persistence, service logic)
├─ url-shortener-react/     # React frontend (UI for shortening and stats)
└─ README.md                # <-- this file

````
(See the two folders above in this repository). :contentReference[oaicite:2]{index=2}


## Prerequisites
- JDK 11+ (or according to backend `pom.xml`)  
- Maven (or Gradle)  
- Node.js + npm (or yarn)  
- A relational database (Postgres/MySQL) or you can run with embedded H2 for local testing  
- (Optional) Docker & docker-compose



## Quickstart — local (recommended for development)

### 1. Clone
```bash
git clone https://github.com/EmbarkXOfficial/url-shortener-project.git
cd url-shortener-project
````

### 2. Backend — configure and run

1. Open `url-shortener-sb/` and create an environment file or update `application.properties` / `application.yml` with your DB credentials. Example `.env` / properties:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/url_shortener
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
server.port=8080
```

2. Run with Maven:

```bash
cd url-shortener-sb
mvn spring-boot:run
```

The backend should start on `http://localhost:8080` (or the port configured).

> Tip: For quick testing you can use H2 (in-memory DB) by switching the profile or updating datasource to H2 in `application.properties`.

### 3. Frontend — run dev server

```bash
cd ../url-shortener-react
npm install
npm start
```

The frontend dev server typically runs on `http://localhost:3000` and connects to the backend API.



## Docker (optional)

If you prefer Docker, add a `Dockerfile` for both backend and frontend and optionally a `docker-compose.yml` to orchestrate the app + database. Example `docker-compose` snippet (illustrative — adapt to your app paths and images):

```yaml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: url_shortener
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - db-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  backend:
    build: ./url-shortener-sb
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/url_shortener
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres
    depends_on:
      - db
    ports:
      - "8080:8080"

  frontend:
    build: ./url-shortener-react
    ports:
      - "3000:3000"

volumes:
  db-data:
```


## API (example)

The exact routes may vary — check the backend controllers for exact paths. Typical endpoints used by the frontend include:

* `POST /api/shorten` — create a short URL (request body contains original URL; response returns short code / short URL).
* `GET /{shortCode}` — redirect to the original URL and increment click count.
* `GET /api/links/{shortCode}/stats` — return analytics (click count, creation date, last accessed).


## Database / Schema (example)

A minimal schema the backend uses (conceptual):

```sql
CREATE TABLE links (
  id BIGSERIAL PRIMARY KEY,
  short_code VARCHAR(16) UNIQUE NOT NULL,
  original_url TEXT NOT NULL,
  click_count BIGINT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
);
```


## How it works (high-level)

1. A user submits a long URL.
2. Backend generates a short code (e.g., base-N encoding of an ID or random token with collision checks), stores mapping in DB.
3. When the short URL is accessed, backend looks up the original URL and issues an HTTP redirect (302/301) while logging the click for analytics.
4. Frontend interacts with the backend API to create links and display stats.


