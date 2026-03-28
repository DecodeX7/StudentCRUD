<div align="center">

# 🎓 StudentCRUD

### A Clean, Containerized Student Management System built with ASP.NET Core MVC & PostgreSQL

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-MVC-5C2D91?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/apps/aspnet)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-8.0.2-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![EF Core](https://img.shields.io/badge/Entity_Framework-Core_8.0-6DB33F?style=for-the-badge)](https://docs.microsoft.com/en-us/ef/core/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![C#](https://img.shields.io/badge/C%23-42.4%25-239120?style=for-the-badge&logo=csharp&logoColor=white)]()

<br/>

**⭐ [Star this Repo](https://github.com/DecodeX7/StudentCRUD) &nbsp;|&nbsp; 🐛 [Report a Bug](https://github.com/DecodeX7/StudentCRUD/issues) &nbsp;|&nbsp; 🍴 [Fork It](https://github.com/DecodeX7/StudentCRUD/fork)**

<br/>

![HTML](https://img.shields.io/badge/HTML-51.9%25-E34F26?style=flat-square&logo=html5&logoColor=white)
![C#](https://img.shields.io/badge/C%23-42.4%25-239120?style=flat-square&logo=csharp&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-4.1%25-1572B6?style=flat-square&logo=css3&logoColor=white)

</div>

---

## 🌟 Overview

**StudentCRUD** is a clean, no-nonsense full-stack web application for managing student records — built as a solid demonstration of real-world **CRUD operations** using the ASP.NET Core MVC pattern with a **PostgreSQL** backend.

This project showcases production-grade practices: EF Core with auto-migrations on startup, a multi-stage Dockerized build pipeline, a well-structured MVC architecture, and a polished Razor + Bootstrap UI. Whether you're learning the stack or need a reference implementation, StudentCRUD has you covered.

---

## ✨ Features

### 📋 Student Management (Full CRUD)
- ➕ **Create** — Add new student records via a clean, validated form
- 📖 **Read** — Browse all students in a structured, responsive table
- ✏️ **Update** — Edit any student's details with a pre-filled form
- 🗑️ **Delete** — Remove student records with confirmation safeguards
- 🖼️ **Image Support** — Student profile image storage via `wwwroot/images/`

### ⚙️ Backend & Infrastructure
- ASP.NET Core MVC on .NET 8 — fast, modern, production-grade framework
- Entity Framework Core with **PostgreSQL** via `Npgsql` provider
- **Auto-migrations on startup** — database is always up-to-date on deploy
- Clean `AppDbContext` with typed `DbSet` for student entities
- HSTS & HTTPS redirection enabled for production security
- Graceful error handling with custom error pages

### 🐳 Docker & Deployment
- **Multi-stage Dockerfile** — lean final image using `aspnet:8.0` runtime only
- Exposes port `8080` — ready for any cloud container platform
- Environment variable-based connection string configuration
- Build once, run anywhere — fully platform-agnostic

---

## 🛠️ Tech Stack

| Layer | Technology | Version |
|---|---|---|
| **Framework** | ASP.NET Core MVC | .NET 8.0 |
| **Language** | C# | Latest |
| **Frontend** | Razor Views + Bootstrap | — |
| **Styling** | CSS3 (custom `site.css`) | — |
| **ORM** | Entity Framework Core | 8.0.2 |
| **Database** | PostgreSQL (via Npgsql) | 8.0.2 |
| **Containerization** | Docker (multi-stage build) | — |
| **Image Storage** | `wwwroot/images/` (static files) | — |

---

## 📦 NuGet Packages

| Package | Version | Purpose |
|---|---|---|
| `Npgsql.EntityFrameworkCore.PostgreSQL` | 8.0.2 | PostgreSQL database provider |
| `Microsoft.EntityFrameworkCore` | 8.0.2 | Core ORM engine |
| `Microsoft.EntityFrameworkCore.Design` | 8.0.2 | Design-time migration tooling |
| `Microsoft.EntityFrameworkCore.Tools` | 8.0.2 | CLI migration commands |
| `Microsoft.VisualStudio.Web.CodeGeneration.Design` | 8.0.0 | Scaffolding support |

---

## 📁 Project Structure

```
StudentCRUD/
│
├── Controllers/
│   └── StudentController.cs       # CRUD action methods (Index, Create, Edit, Delete, Details)
│
├── Models/
│   └── Student.cs                 # Student entity model
│
├── Data/
│   └── AppDbContext.cs            # EF Core database context
│
├── Migrations/                    # Auto-generated EF Core migration files
│
├── Views/
│   ├── Student/
│   │   ├── Index.cshtml           # Student list view
│   │   ├── Create.cshtml          # Add new student form
│   │   ├── Edit.cshtml            # Edit student form
│   │   ├── Details.cshtml         # Student detail view
│   │   └── Delete.cshtml          # Delete confirmation view
│   ├── Shared/
│   │   ├── _Layout.cshtml         # Base layout template
│   │   └── Error.cshtml           # Error page
│   └── Home/
│       └── Index.cshtml           # Landing/home page
│
├── wwwroot/
│   ├── css/
│   │   └── site.css               # Custom styles
│   ├── js/                        # Client-side scripts
│   └── images/                    # Student profile image storage
│
├── Properties/
│   └── launchSettings.json
│
├── Dockerfile                     # Multi-stage container build
├── Program.cs                     # App entry point, DI setup & auto-migration
├── appsettings.json               # Configuration (DB connection string)
├── StudentCRUD.csproj             # Project dependencies
└── StudentCRUD.slnx               # Solution file
```

---

## 🗄️ Database

The application uses a single `Students` table managed entirely through EF Core Code-First migrations.

```
Students
├── Id              (Primary Key — auto-generated)
├── Name            (Student full name)
├── Email           (Contact email)
├── Phone           (Phone number)
├── Course          (Enrolled course/branch)
├── ImagePath       (Relative path to profile image in wwwroot/images/)
└── [Additional fields as per model]
```

> 💡 **Auto-Migration on Startup** — `db.Database.Migrate()` is called in `Program.cs` during app initialization, so the database schema is always synchronized automatically — no manual migration steps needed after deployment.

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8)
- [PostgreSQL](https://www.postgresql.org/download/) running locally
- [Docker](https://www.docker.com/) *(optional — for containerized run)*

---

### Option A — Run with .NET CLI

**1. Clone the repository**
```bash
git clone https://github.com/DecodeX7/StudentCRUD.git
cd StudentCRUD
```

**2. Set up your PostgreSQL connection string**

Edit `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=StudentCRUDDb;Username=postgres;Password=yourpassword"
  }
}
```

**3. Run the application**
```bash
dotnet run
```

> ✅ Migrations are applied **automatically** on startup — no need to run `dotnet ef database update` manually!

**4. Open in your browser**
```
https://localhost:5001
```

---

### Option B — Run with Docker 🐳

**1. Build the Docker image**
```bash
docker build -t student-crud .
```

**2. Run the container**
```bash
docker run -p 8080:8080 \
  -e ConnectionStrings__DefaultConnection="Host=host.docker.internal;Database=StudentCRUDDb;Username=postgres;Password=yourpassword" \
  student-crud
```

**3. Open in your browser**
```
http://localhost:8080
```

#### What the Dockerfile does:
```dockerfile
# Stage 1 — Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app/publish

# Stage 2 — Runtime (lean final image)
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "StudentCRUD.dll"]
```

> The multi-stage build keeps the final image lightweight — only the ASP.NET runtime, not the full SDK.

---

## 🔄 CRUD Operation Flow

```
┌──────────┐     ┌────────────────────┐     ┌──────────────────┐     ┌────────────┐
│  Browser │ ──► │  StudentController │ ──► │  AppDbContext     │ ──► │ PostgreSQL │
│  (Razor) │ ◄── │  (MVC Actions)     │ ◄── │  (EF Core ORM)   │ ◄── │ Database   │
└──────────┘     └────────────────────┘     └──────────────────┘     └────────────┘

  GET /Student          →   Index()     →   SELECT * FROM Students
  GET /Student/Create   →   Create()    →   Render empty form
  POST /Student/Create  →   Create()    →   INSERT INTO Students
  GET /Student/Edit/1   →   Edit(1)     →   SELECT WHERE Id = 1
  POST /Student/Edit/1  →   Edit()      →   UPDATE Students SET ...
  POST /Student/Delete  →   Delete()    →   DELETE FROM Students WHERE Id = 1
```

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/YourFeature`)
3. **Commit** your changes (`git commit -m 'Add YourFeature'`)
4. **Push** to the branch (`git push origin feature/YourFeature`)
5. **Open** a Pull Request

---

## 📄 License

This project is open-source and available under the **MIT License** — use it, learn from it, build on it.

---

## 👨‍💻 Author

<div align="center">

**DecodeX7**

*B.Tech CSE (AI) · Full Stack Developer*

[![GitHub](https://img.shields.io/badge/GitHub-DecodeX7-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DecodeX7)

<br/>

*Found this useful? Drop a ⭐ on the repo — it genuinely means a lot!*

</div>

---

<div align="center">

Built with 💙 using ASP.NET Core · PostgreSQL · Entity Framework Core · Docker

</div>
