# CareerFlow API

CareerFlow API is a backend portfolio project for tracking job search progress.

## Project idea

The application helps users manage:

- companies
- job applications
- application statuses
- interviews
- notes
- documents
- job search statistics

## Tech stack

- Java 17
- Spring Boot
- Spring Web
- Spring Security
- PostgreSQL
- Spring Data JPA / Hibernate
- Liquibase
- MapStruct
- Bean Validation
- JUnit 5
- Mockito
- Testcontainers
- Docker Compose
- Swagger / OpenAPI

## Architecture

The project follows layered architecture:

- controller
- service
- repository
- dto
- mapper
- entity
- exception
- config
- security

## Current status

Initial Spring Boot project setup with a public health check endpoint.

## Health check

```http
GET /api/v1/health