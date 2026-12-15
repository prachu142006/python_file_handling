# File Handling Practice

This workspace contains Python file-handling examples and setup notes for Django and FastAPI projects.

## Contents

- `csv_files.py` - Reads `students.csv` and prints each row.
- `students.csv` - Sample student data used by the CSV example.
- `django project.txt` - Common Django setup and command-line reference.
- `fastapi_database_connection_documentation.txt` - FastAPI virtual environment and SQLAlchemy database setup notes.

## CSV Example

Run the CSV example with:

```powershell
python csv_files.py
```

The script currently uses an absolute Windows path to `students.csv`. Update that path in `csv_files.py` if the project is moved or the file is stored in a different location.

## Django Quick Start

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

Install Django and start a project:

```powershell
python -m pip install Django
django-admin startproject ProjectName
cd ProjectName
python manage.py runserver
```

For migration and application-management commands, see `django project.txt`.

## FastAPI and Database Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\activate.bat
```

Create a `requirements.txt` containing FastAPI, Uvicorn, SQLAlchemy, PyMySQL, and Pydantic, then install the dependencies:

```powershell
pip install -r requirements.txt
```

The FastAPI documentation file includes an example SQLAlchemy MySQL connection setup. Replace the example database credentials with credentials managed securely before using the project.

## Security Note

Do not commit database passwords or other credentials to source control. Use environment variables or a secrets manager for real applications.
