# Django REST API – Recipe Management Service

A production-oriented backend project built with **Django REST Framework**, focusing on **API design, test-driven development, CI/CD, and cloud deployment**.

This project was initially inspired by an advanced DRF course, but the codebase has been **restructured, documented, and extended** to reflect real-world backend engineering practices rather than a tutorial-style implementation.


## Project Goals

This project was created to practice and demonstrate:

- Designing a scalable RESTful API with Django
- Applying Test-Driven Development (TDD) in backend systems
- Structuring a Django project for long-term maintainability
- Automating tests and checks with GitHub Actions
- Deploying a containerized Django application to AWS

## Core Features

- Token-based user authentication
- Custom user model (configured from project start)
- CRUD APIs for recipes, tags, and ingredients
- Image upload support for recipes
- Filtering and query optimization
- Auto-generated API documentation (Swagger / OpenAPI)
- Comprehensive unit and API tests

## Architecture Overview
```
app/
├── core/       # Shared models, base classes, and utilities
├── user/       # Authentication logic and custom user model
├── recipe/     # Domain logic: recipes, tags, ingredients, images
└── app/        # Django settings, URL routing, and entrypoints

docs/
├── 01-preparations.md
```

### Design Considerations

- Domain logic is separated into independent Django apps to reduce coupling
- Shared logic lives in `core` to avoid circular dependencies
- A custom user model is used from day one to prevent future migration issues
- API-first design: all functionality is exposed and tested via REST endpoints


## Tech Stack

- **Backend:** Django, Django REST Framework
- **Database:** PostgreSQL
- **Authentication:** Token-based authentication
- **Containerization:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **API Documentation:** Swagger / OpenAPI
- **Deployment:** AWS

## Development Workflow

1. Local development using Docker Compose
2. Write tests before or alongside implementation (TDD where applicable)
3. Run automated tests and linting via GitHub Actions on every pull request
4. Generate and validate API documentation continuously


## Testing Strategy

- **Unit Tests**
  - Models
  - Utility functions
  - Validation logic

- **API Tests**
  - Authentication and permissions
  - CRUD endpoints
  - Filtering behavior
  - File uploads

Testing focuses on **behavior and contracts**, allowing refactoring
without breaking external API consumers.

## API Documentation

The project provides an interactive API documentation interface via Swagger,
allowing developers to explore and test endpoints directly.

> Swagger UI is automatically generated from the API schema.


## Learning Notes & Engineering Decisions

Each major stage of the project includes engineering notes that document:

- Design decisions and trade-offs
- Common pitfalls and debugging insights
- Reflections on what could be improved or extended

📁 See detailed notes in the [`docs/`](./docs) directory.

Example topics include:
- API design and domain modeling
- Authentication strategy
- Test-driven development in DRF
- CI/CD pipeline setup
- Deployment considerations on AWS

---

## Deployment

The application is containerized and deployed to AWS.
The deployment process includes:

- Environment-based configuration
- Secure handling of secrets
- Database migrations in production
- Static and media file management

> This repository focuses on backend implementation;
> infrastructure details are documented at a high level.


## Reference

This project is inspired by the following course repository:

https://github.com/LondonAppDeveloper/c2-recipe-app-api-2

All code in this repository was written, organized, and documented independently as part of a personal learning and portfolio project.


## Possible Extensions

- Role-based permissions (admin vs regular users)
- API versioning
- Caching with Redis
- Asynchronous tasks with Celery
- Rate limiting and monitoring