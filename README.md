# Take Home Coding Challenge - Any Language of Your Choice

## 📋 Expectations

Be prepared to walk us through:

- Your design choices
- How your API works
- Any challenges you encountered

## 🛠️ What You Need for the Interview

### Language & Framework
Use any programming language and web framework of your choice (e.g., Flask, FastAPI, Spring Boot, Express, etc.) to run a local development server that exposes the required REST API endpoints.

### IDE
Bring your preferred development environment or code editor (e.g., VS Code, IntelliJ, PyCharm, etc.).

### HTTP Client
Be ready to test your API using a REST client such as:
- Postman
- curl
- Or any other tool you're comfortable with

### Dependencies
Ensure all necessary dependencies are installed and ready to run locally. If applicable, include a requirements.txt, package.json, or similar file in your project.

## 🎯 The Challenge

Build a minimal REST API to manage machine learning models in a registry. The service should allow users to:

- Register a new model
- List all registered models
- Retrieve details of a specific model

> **Note**: Prior to the interview, we will introduce a bug into the code you provide. During the session, you'll be asked to identify, scope, and resolve the issue to the best of your ability. This is an opportunity to demonstrate your debugging process, problem-solving skills, and how you communicate technical challenges.

## 📝 Requirements

### Midtier

Define a Model entity with the following fields:

- `id` (UUID)
- `name` (string)
- `version` (string)
- `created_at` (timestamp)

### API Endpoints

Implement the following endpoints:

- `POST /models` – Register a new model
- `GET /models` – List all models
- `GET /models/:id` – Get model details by ID

> **Note**: You may use an in-memory data store (e.g., a dictionary or list). No database is required.

## 📦 Deliverables

Please submit a GitHub repo or zip file that contains your code 24 hours prior to your interview:

- Source code
- Append an explanation of your setup and run instructions below

---

## 🚀 Setup & Run Instructions