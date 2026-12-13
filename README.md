# Developer Assessment and Coding Platform (DACP) — Backend

A backend application built with **Python, FastAPI, SQLAlchemy, and Supabase PostgreSQL** for the Developer Assessment and Coding Platform (DACP).

DACP is a platform designed to help developers practice coding challenges, participate in programming contests, evaluate their technical skills, and track their problem-solving progress.

This repository contains the backend services, RESTful APIs, database models, authentication system, and business logic that power the DACP platform.

**Frontend Repository:** [Developer Assessment and Coding Platform](https://github.com/MMunim90/Developer-Assessment-and-Coding-Platform)

## 🚀 Tech Stack

### Backend
- Python
- FastAPI
- Pydantic
- SQLAlchemy
- RESTful API

### Database
- Supabase
- PostgreSQL
- SQLAlchemy ORM

### Authentication & Security
- JWT Authentication
- Password Hashing
- OAuth2 Password Bearer
- Role-Based Access Control
- Environment Variable Configuration

### Tools
- Git & GitHub
- VS Code
- Postman
- Swagger UI
- Uvicorn

## ✨ Features

### 🔐 Authentication & User Management
- User registration
- User login and authentication
- JWT-based authentication and authorization
- Password hashing and verification
- Role-based access control (Admin and Developer)
- User profile retrieval and management
- Personal information updates
- Password updates
- Account deletion

### 💻 Coding Challenge Management
- Create coding challenges
- Retrieve all available challenges
- Retrieve individual challenge details
- Update existing challenges
- Delete challenges
- Difficulty-based challenge classification
- Challenge rating management
- Challenge topic and tag management

### 🏆 Programming Contest Management
- Retrieve available programming contests
- Create and manage contest information
- Contest registration
- Prevent duplicate contest registrations
- Retrieve registered contests
- Contest status management based on start and end times

### 👨‍💻 Developer Profiles
- Public developer profile retrieval
- Developer rating and maximum rating
- Developer account information
- Developer statistics
- Public profile access by developer ID

### 🥇 Leaderboard & Platform Statistics
- Developer leaderboard
- Rating-based developer ranking
- Maximum rating tracking
- Platform statistics retrieval
- Administrative platform statistics updates

### ⚙️ Backend Architecture
- RESTful API development using FastAPI
- Request and response validation using Pydantic
- Database operations using SQLAlchemy
- PostgreSQL integration with Supabase
- CRUD operations
- Dependency-based authentication
- Separation of frontend and backend applications

### 🚧 Planned Features
- Code execution engine
- Automated test-case evaluation
- Code submission management
- Submission verdicts and result tracking
- Execution time and memory usage tracking
- Per-user problem-solving progress
- Detailed assessment evaluation

*Note: Planned features are not presented as completed backend functionality.*

## 🏗️ Architecture

```text
                 DACP Frontend
                  React + Vite
                      |
                      |
               HTTP Requests
                 REST API
                      |
                      v
                FastAPI Backend
                      |
          ┌───────────┼───────────┐
          |           |           |
          v           v           v
       User APIs  Challenge APIs  Contest APIs
          |           |           |
          └───────────┼───────────┘
                      |
          ┌───────────┼───────────┐
          |           |           |
          v           v           v
     Authentication  Validation  Business Logic
          |           |           |
          └───────────┼───────────┘
                      |
                      v
                SQLAlchemy ORM
                      |
                      v
             Supabase PostgreSQL
                      |
          ┌───────────┼───────────┐
          |           |           |
          v           v           v
        Users     Challenges   Contests
                      |
                      v
              Contest Registrations
```

## 📁 Project Structure

```text
DACP---Backend/
│
├── router/
│   └── (API route modules, if configured)
│
├── .env
├── .gitignore
├── database.py
├── main.py
├── models.py
├── schemas.py
├── requirements.txt
│
└── README.md
```

*Adjust this structure if your actual backend contains additional modules or folders.*

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.10+
- pip
- Git
- A Supabase account
- VS Code or another code editor

### 1. Clone the Repository

```bash
git clone https://github.com/MMunim90/DACP-Backend.git
cd DACP---Backend
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the backend root directory.

```env
DATABASE_URL=your_supabase_postgresql_connection_string
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Replace the placeholder values with your actual configuration.

**Important:** Use a strong, randomly generated secret key and never expose your database credentials or JWT secret publicly.

### 5. Run the Backend Server

```bash
uvicorn main:app --reload
```

The backend server will be available at:

```text
http://127.0.0.1:8000
```

## 🗄️ Database Setup

DACP uses **Supabase PostgreSQL** as its database.

Follow these steps:

1. Create a project at [Supabase](https://supabase.com/).
2. Configure the PostgreSQL database.
3. Copy your PostgreSQL connection string.
4. Add the connection string to your backend `.env` file.
5. Configure SQLAlchemy to connect to the database.
6. Create the required tables and relationships.
7. Keep your database credentials private.

## 🔐 Environment Variables

Never commit sensitive information such as:

- Database connection strings
- JWT secret keys
- Passwords
- API keys
- Private credentials

Recommended `.gitignore` entries:

```gitignore
.env
venv/
__pycache__/
*.py[cod]
.pytest_cache/
.idea/
.vscode/
```

## 📡 API Documentation

FastAPI automatically generates interactive API documentation.

After starting the backend server, access:

| Documentation | URL |
|---|---|
| Swagger UI | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |

Use these interfaces to explore, test, and understand the available API endpoints.

## 🛠️ Development Workflow

1. Design database models using SQLAlchemy.
2. Define request and response schemas using Pydantic.
3. Develop API endpoints using FastAPI.
4. Implement authentication and authorization.
5. Connect the backend to Supabase PostgreSQL.
6. Integrate frontend components with backend REST APIs.
7. Test API endpoints using Swagger UI and Postman.
8. Test database operations and application functionality.
9. Improve API performance, security, and maintainability.

## 🚧 Project Status

**Currently under active development.**

The backend currently supports core DACP functionality, including:

- User authentication and profile management
- Role-based authorization
- Coding challenge management
- Contest management and registration
- Public developer profiles
- Developer leaderboard
- Platform statistics

Code execution, automated test-case evaluation, and the complete submission workflow are planned for future development.

## 👨‍💻 Author

**MD. Shahan Al Munim**

- GitHub: [@MMunim90](https://github.com/MMunim90)
- LinkedIn: [MD. Shahan Al Munim](https://www.linkedin.com/in/m-munim)

## 📄 License

This project is intended to be distributed under the MIT License.

Add a `LICENSE` file to the repository containing the official MIT License text before distributing it under that license.