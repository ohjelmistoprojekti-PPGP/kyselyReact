# Survey Application

A full-stack survey management application built with Spring Boot as part of a Software Project course at Haaga-Helia University of Applied Sciences.

## Features

- **Create Surveys** – Build surveys with a name, description, and date range
- **Add Questions** – Support for multiple question types (text input, radio buttons)
- **Edit & Delete** – Full CRUD operations for surveys and questions
- **Collect Responses** – REST API for submitting and retrieving survey responses
- **View Results** – See all collected responses for each survey

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Java 17, Spring Boot 3.5 |
| Database | H2 (in-memory), Spring Data JPA |
| Frontend | Thymeleaf, Bootstrap 5 |
| API | RESTful endpoints with Spring Data REST |
| DevOps | Docker, Maven |

## Project Structure

```
src/main/java/ppg/spring/springrepository/
├── domain/           # Entity classes & JPA repositories
│   ├── Survey.java
│   ├── Question.java
│   └── Response.java
├── web/              # Controllers
│   ├── SurveyController.java      # MVC controller (Thymeleaf views)
│   └── SurveyRestController.java  # REST API endpoints
└── SpringrepositoryApplication.java
```

## REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/surveys` | List all surveys |
| GET | `/api/surveys/{id}` | Get single survey |
| GET | `/api/surveys/{id}/questions` | Get questions for a survey |
| POST | `/api/surveys/{id}/responses` | Submit responses |
| GET | `/api/surveys/{id}/responses` | Get all responses for a survey |

## Getting Started

### Prerequisites
- Java 17+
- Maven 3.8+

### Run Locally

```bash
# Clone the repository
git clone <repository-url>
cd kysely-spring

# Run the application
./mvnw spring-boot:run
```

The app will be available at `http://localhost:8080`

### Run with Docker

```bash
docker build -t kysely-app .
docker run -p 8080:8080 kysely-app
```

## Screenshots

The application provides a web interface to:
1. View all surveys on the homepage
2. Create new surveys with questions
3. Edit existing surveys
4. Delete surveys with confirmation
5. View survey details and responses

## Authors

Developed as a team project for the Software Project 1 course (Ohjelmistoprojekti 1) at Haaga-Helia UAS.
