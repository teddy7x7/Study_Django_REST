# Project Preparations & Bootstrapping

This document records the **initial setup and preparatory work**
required before active feature development began.

The purpose of these steps is to establish a **repeatable, automated,
and production-oriented development environment**.


## 1. Docker Hub Access & Secrets Configuration

To enable automated image builds and pushes in CI, a Docker Hub access
token was created and configured in the GitHub repository.

### Actions Secrets

The following secrets were added to GitHub Actions:

- `DOCKERHUB_USER`
- `DOCKERHUB_TOKEN`

These credentials are used exclusively by the CI pipeline and are never
hard-coded in the repository.

**Rationale**
- Keeps credentials out of source control
- Allows seamless Docker image publishing during CI runs


## 2. Dockerfile & Docker Compose Setup

A `Dockerfile` was created to define a reproducible runtime environment
for the Django application.

Docker Compose was introduced to orchestrate:
- Django application container
- PostgreSQL database
- Supporting services for local development

**Goals**
- Eliminate environment drift across machines
- Make onboarding and local setup predictable
- Mirror production-like behavior during development


## 3. flake8 Configuration

`flake8` was configured to enforce consistent code style and catch
common issues early in the development cycle.

Linting rules were intentionally kept strict to:
- Improve long-term readability
- Reduce code review overhead
- Surface potential bugs before runtime

Linting is later integrated into the CI pipeline.


## 4. Running the Project with Docker Compose

After the container and service definitions were completed, the project
was verified by running the full stack locally using Docker Compose.

This step ensured:
- Containers build successfully
- Environment variables are correctly wired
- Django can connect to the database service
- The application starts reliably from a clean state


## 5. GitHub Actions Configuration

GitHub Actions was configured as the CI system to automate:

- Test execution
- Linting checks
- Docker image build validation

The CI pipeline acts as a quality gate, preventing regressions and
ensuring that every change is verified before being merged.


## Summary

These preparation steps establish the technical foundation of the
project.

By completing them early, subsequent development can focus on
**domain logic and features**, rather than environment and tooling
issues.
