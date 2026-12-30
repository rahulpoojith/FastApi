# AI Knowledge Hub

A beginner-friendly backend project built with **Python** and **FastAPI**. The goal is to learn how real-world REST APIs are designed, validated, and documented by building a small knowledge/document management API step by step.

> **Project status:** Learning / in progress. The current implementation covers foundational API concepts. Database persistence, authentication, and AI-powered retrieval are planned future improvements—not yet implemented.

## What this project is for

AI Knowledge Hub is being developed as a backend foundation for a future application where users can create, manage, and search knowledge documents.

The initial focus is on understanding backend engineering fundamentals:

- How HTTP requests and responses work
- How REST API endpoints are designed
- Path parameters and query parameters
- Creating resources with `POST`
- Validating request data with Pydantic
- Controlling response structure with response models
- Returning appropriate HTTP status codes and errors
- Testing endpoints through Swagger UI

## Technology stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | Building REST APIs |
| Pydantic | Request-data validation and response schemas |
| Uvicorn | ASGI server used to run the application |
| Swagger UI / OpenAPI | Interactive API documentation and testing |
| Git | Version control |

## Current features

The project has been developed incrementally while learning FastAPI.

### Basic endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Root/welcome endpoint |
| `GET` | `/health` | Basic application health check |
| `GET` | `/greet` | Greeting using a query parameter |
| `GET` | `/greet/{name}` | Greeting using a path parameter |
| `GET` | `/about` | Returns basic application/about information |

### Document endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/documents` | Retrieves documents with optional query filters such as `category` and `limit` |
| `GET` | `/documents/{document_id}` | Retrieves a document using its ID |
| `GET` | `/search` | Searches using a required `keyword` and optional `limit` |

### User endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/users` | Accepts and validates user data using a Pydantic request model |
| `GET` | `/users/{user_id}/profile` | Retrieves a user profile using the user ID |

The exact response schemas and behavior may evolve as the project progresses.

## Concepts covered so far

1. FastAPI application setup and route decorators
2. HTTP `GET` requests
3. Path parameters
4. Query parameters
5. Required and optional parameters
6. Type hints and automatic request validation
7. HTTP `POST` requests and JSON request bodies
8. Pydantic `BaseModel`
9. Pydantic field constraints and custom validation
10. Request models versus response models
11. HTTP status codes
12. Raising `HTTPException` for API errors

## Project structure

The project is currently kept intentionally simple:

```text
FastAPI/
├── .venv/              # Local Python virtual environment (not committed)
├── main.py             # FastAPI application and route definitions
├── README.md           # Project documentation
└── requirements.txt    # Project dependencies (add/update as dependencies are finalized)
```

As the application grows, the code can be organized into separate folders for routers, schemas, services, database models, and configuration.

## Getting started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd FastAPI
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

### 3. Activate the virtual environment

**macOS / Linux:**

```bash
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

If a `requirements.txt` file is present:

```bash
pip install -r requirements.txt
```

Otherwise, install the current core packages:

```bash
pip install fastapi "uvicorn[standard]" "pydantic[email]"
```

### 5. Run the development server

From the directory containing `main.py`:

```bash
python -m uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## API documentation and testing

FastAPI automatically generates interactive API documentation.

- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc
- **OpenAPI schema:** http://127.0.0.1:8000/openapi.json

Use Swagger UI to inspect available endpoints, provide path/query parameters, submit JSON request bodies, and review responses and validation errors.

## Example requests

### Health check

```http
GET /health
```

Example response:

```json
{
  "status": "healthy"
}
```

### Get documents with query parameters

```http
GET /documents?category=AI&limit=5
```

### Get a document by ID

```http
GET /documents/10
```

### Search documents

```http
GET /search?keyword=Python&limit=5
```

### Create a user

The exact fields depend on the current `User` Pydantic model. A representative request body is:

```json
{
  "username": "rahul",
  "email": "rahul@example.com",
  "age": 26
}
```

## Validation and error handling

FastAPI uses Pydantic models and Python type annotations to validate incoming request data. Invalid inputs are automatically rejected with an HTTP `422 Unprocessable Content` response and details about the validation issue.

For application-level errors, FastAPI provides `HTTPException`. For example, an endpoint can return `404 Not Found` when a requested document or user does not exist.

Response models can also define which fields are returned to the client. Sensitive values, such as passwords, should never be returned in API responses. Passwords must be securely hashed before storage; response filtering alone is not password security.

## Planned improvements

The following are learning and development goals, not claims about features already implemented:

- [ ] Complete document CRUD operations (create, read, update, delete)
- [ ] Add a persistent database such as PostgreSQL
- [ ] Introduce SQLAlchemy and database migrations
- [ ] Separate routers, schemas, services, and database logic
- [ ] Add authentication and authorization
- [ ] Add automated tests with `pytest` and FastAPI `TestClient`
- [ ] Add document upload and text extraction
- [ ] Add embeddings and vector search
- [ ] Build Retrieval-Augmented Generation (RAG) functionality
- [ ] Integrate an LLM for question answering over stored knowledge

## Learning approach

This repository is being built progressively. Each feature is intended to reinforce a backend concept before introducing the next layer of complexity. The early endpoints are educational examples; they should not be treated as production-ready implementations.

## Author

**Rahul P.**

Learning backend development with Python and FastAPI, with the long-term goal of building AI-powered applications.
