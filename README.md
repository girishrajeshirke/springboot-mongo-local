# Spring Boot + MongoDB (local) — Ready to Run

This is a minimal Spring Boot app that connects to **MongoDB running locally** at `mongodb://localhost:27017/demo_db` and exposes simple CRUD APIs for a `User` collection.

## Prereqs
- Java 17+
- Maven 3.9+
- MongoDB running locally on port 27017

## Run
```bash
mvn spring-boot:run
```

## API (HTTP)
- **List** users  
  `GET http://localhost:8080/api/users`

- **Create** user  
  `POST http://localhost:8080/api/users`  
  Body (JSON):
  ```json
  { "name": "Alice", "email": "alice@example.com" }
  ```

- **Get by id**  
  `GET http://localhost:8080/api/users/{id}`

- **Update**  
  `PUT http://localhost:8080/api/users/{id}`  
  Body (JSON):
  ```json
  { "name": "Alice Smith", "email": "alice@example.com" }
  ```

- **Delete**  
  `DELETE http://localhost:8080/api/users/{id}`

## Change DB / URI
Edit `src/main/resources/application.yml`:
```yaml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/demo_db
```

## Notes
- Uses Spring Data MongoDB (`spring-boot-starter-data-mongodb`)
- Validation with `spring-boot-starter-validation`
- ID stored as hex string for simplicity
