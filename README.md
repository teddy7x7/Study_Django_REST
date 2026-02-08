# Study Django Rest API (Django REST Framework (DRF) )

## Sections
1. App Design
    * 19 API Endpoints
    * User Authentication
    * Browsable Admin Interface
    * Browsable API Swagger

2. Test Driven Development (TDD)

3. System Setups

4. Project Setups

5. Configure Github Actions

6. TDD/Unit test in Django

7. Configure Database

8. Create User Model

9. Setup Django Admin

10. Automated API Documentation

11. Build User, Recipe, Tags, Ingredients, Image APIs

12. Implement Filtering

13. Deployment to AWS

## Tech Stack
* Core: Django (ORM, Admin), Django REST Framework
* Storage: PostgreSQL
* Environment: Docker 
* CI/CD: GitHub Actions
* API Specs: Swagger / OpenAPI
* Protocols: RESTful API

## Project Structure
```
app/
├── core/       # Shared logic: Database models, mixins, and utils
├── user/       # Authentication, User profiles, and JWT/Token logic
├── recipe/     # Business logic: Ingredients, Tags, and Recipe CRUD
└── app/        # Django settings, URL routing, and WSGI/ASGI
```