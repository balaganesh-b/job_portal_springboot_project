# 🧳 Job Portal API – Java Spring Boot

A simple **Job Portal REST API** built with **Java, Spring Boot, Spring Data JPA, and SQL (H2)**.

This project is designed to showcase skills relevant for a **Java Software Engineer** role:
- Java 17, Spring Boot
- REST API design
- JPA + SQL (H2 in-memory DB)
- Clean layered architecture (Controller → Service → Repository → Entity)
- Ready for integration with **React/Angular frontend**

## 🚀 Features

- Create a new job posting
- List all jobs
- Get job by ID
- Update existing job
- Delete job

## 🧰 Tech Stack

- Java 17
- Spring Boot 3
- Spring Web
- Spring Data JPA
- H2 Database
- Maven

## ▶️ How to Run

```bash
mvn clean spring-boot:run
```

App will start on: `http://localhost:8080`

H2 console: `http://localhost:8080/h2-console`  
(JDBC URL is configured in `application.properties`)

## 🔌 API Endpoints (Job)

Base URL: `/api/jobs`

- `GET /api/jobs` – Get all jobs
- `GET /api/jobs/{id}` – Get job by ID
- `POST /api/jobs` – Create new job
- `PUT /api/jobs/{id}` – Update job
- `DELETE /api/jobs/{id}` – Delete job

## 🧪 Sample cURL

```bash
curl -X POST http://localhost:8080/api/jobs   -H "Content-Type: application/json"   -d '{
    "title": "Java Software Engineer",
    "company": "Example Corp",
    "location": "Remote",
    "type": "Full-Time",
    "description": "Work on Java, Spring Boot, React.",
    "salaryRange": "8 LPA - 15 LPA"
  }'
```

## 💼 How This Matches the Job Description

- Uses **Java + Spring Boot + REST APIs**
- Interacts with **SQL DB (H2)**, can be configured to MySQL/PostgreSQL
- Clean, maintainable codebase with layered design
- Perfect backend to pair with a **React/Angular frontend** hosted in another repo or monorepo.
