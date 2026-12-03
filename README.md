# SmartZone

Spring MVC training project for an online shop. Visitors can browse the catalog, registered users can place and review orders, and administrators can manage articles and categories.

## Features

- Catalog with pagination, article-model search and category filtering.
- Account registration and login with an HTTP session and BCrypt password hashing.
- Cart quantities and totals managed in the browser with `localStorage`.
- Order confirmation and history backed by MariaDB.
- Article and category administration; article deletion hides the article from the catalog.

## Stack

Java 17, Spring Boot 4.0.5, Spring MVC, Spring Data JPA, Spring Security, Thymeleaf, Bootstrap, MariaDB and Maven. See the [Maven configuration](pom.xml) and the [Thymeleaf templates](src/main/resources/templates/).

## Run locally

1. Start MariaDB. The [application configuration](src/main/resources/application.properties) targets `localhost:3308` and the `stockmvc` database.
2. Use a disposable local database and set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` for your setup as needed. Spring updates the schema at startup.
3. Start the application from the repository root:

```bash
bash ./mvnw spring-boot:run
```

On Windows, use `.\mvnw.cmd spring-boot:run`. Open [the catalog](http://localhost:8080/index) after startup.

## Tests and scope

`bash ./mvnw test` (Windows: `.\mvnw.cmd test`) runs the Spring context test against the configured database. This is a local training project: session and role checks are performed in controllers, and the security configuration is not a production deployment template.
