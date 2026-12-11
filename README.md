# Back-End-Development-Pictures

A Flask-based RESTful microservice for managing picture records, built as part of the Back-End Development Capstone project. It supports full CRUD operations, health checks, record counting, and automated testing with PyTest.

## Features

* **Health & Status Monitoring:** Check service availability and total picture count.
* **CRUD REST API:** Retrieve all pictures, fetch a single picture by ID, create new picture entries, update existing records, and delete pictures.
* **Automated Test Suite:** Comprehensive unit and integration tests using `pytest`.
* **Container-Ready:** Configured for containerization and cloud deployment on IBM Code Engine.

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns the service health status (`{"status": "OK"}`). |
| `GET` | `/count` | Returns the total number of pictures stored. |
| `GET` | `/picture` | Retrieves a list of all pictures. |
| `GET` | `/picture/<int:id>` | Retrieves a specific picture by its ID. |
| `POST` | `/picture` | Adds a new picture record. |
| `PUT` | `/picture/<int:id>` | Updates an existing picture record by ID. |
| `DELETE` | `/picture/<int:id>` | Deletes a picture record by ID. |

## Project Structure

```text
Back-End-Development-Pictures/
├── backend/
│   ├── __init__.py
│   ├── routes.py          # API route definitions
│   └── data/              # Picture JSON data store
├── tests/
│   ├── conftest.py        # PyTest fixtures
│   └── test_api.py        # API endpoint tests
├── app.py                 # Application entry point
├── requirements.txt       # Python dependencies
├── Dockerfile             # Container configuration
└── README.md
