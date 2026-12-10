# 📝 Exam System API

A RESTful **ASP.NET Core Web API (.NET 9)** that powers the Exam System platform. It provides endpoints for authentication, exam creation, question management, exam submission and results.

> Built as a team project during the **ITI Full Stack .NET** scholarship. The Angular frontend is in [ExamSystemUI](https://github.com/Esmael-Mahmoud/ExamSystemUI).

## 🌐 Live demo

- 🔗 [Frontend on GitHub Pages](https://ebrahimshabann.github.io/ExamSystemUI)
- 🔗 [API Swagger UI](https://exampro.runasp.net/swagger/index.html)

## 📦 Features

### 🔐 Authentication and authorization
- User registration and login
- JWT bearer authentication
- Role-based access for teachers and students

### 📋 Exam management
- Teachers create, edit and delete exams, and add multiple question types
- Students take assigned exams, submit answers and view their results

### 📊 Results and scoring
- Automatic grading for multiple-choice questions

## 🛠️ Tech stack

- ASP.NET Core Web API (.NET 9)
- Entity Framework Core (code first, migrations)
- SQL Server
- JWT authentication
- Swagger / OpenAPI with bearer-token support
- CORS configured for the GitHub Pages frontend
- Dockerfile for containerized deployment

## 🧭 Endpoints

| Controller | Responsibility |
|---|---|
| `AuthController` | Register and log in; issues JWTs |
| `ExamController` | Exam CRUD and assignment |
| `QuestionsController` | Question management |
| `ResultController` | Exam submission and results |

The full contract is available in Swagger at `/swagger` when the API runs.

## 🏁 Getting started

### Prerequisites
- .NET 9 SDK
- SQL Server (Express or LocalDB)

### Setup

```bash
git clone https://github.com/Esmael-Mahmoud/ExamSystemAPI.git
cd "ExamSystemAPI/Exam System"
```

1. Set the connection string `ConnectionStrings:cs` in `appsettings.json` to point at your SQL Server.
2. Set the JWT signing key with User Secrets. Use a random string of at least 32 characters, and never commit it:

   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "Jwt:Key" "<a-long-random-secret>"
   ```

3. Create the database and run the API:

   ```bash
   dotnet ef database update
   dotnet run
   ```
