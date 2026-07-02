# Event Management System

A full-stack Event Management System built using **ASP.NET Core Web API**, **Angular**, and **SQL Server**. The application allows administrators to manage events, sessions, speakers, categories, and participants through a secure and user-friendly interface.

---

## Features

- User Registration & Login
- JWT Authentication & Authorization
- Role-Based Access Control
- Event Management (Create, Update, Delete, View)
- Session Management
- Speaker Management
- Category Management
- Participant Registration
- Search and Pagination
- Exception Handling Middleware
- Responsive Angular Frontend
- RESTful Web API

---

## Tech Stack

### Frontend
- Angular
- TypeScript
- HTML
- CSS
- Bootstrap

### Backend
- ASP.NET Core Web API
- C#
- Entity Framework Core
- Repository Pattern
- JWT Authentication

### Database
- SQL Server

### Tools
- Visual Studio 2022
- Visual Studio Code
- Git
- GitHub
- Postman

---

## Project Structure

```
Event-Management-System
│
├── Backend
│   ├── EMS.Application
│   ├── EMS.BAL
│   ├── EMS.DAL
│   ├── EMS.WebAPI
│   └── EMS.sln
│
├── Frontend
│   └── ems
│
└── README.md
```

---

## Modules

- Authentication
- Dashboard
- Event Management
- Session Management
- Speaker Management
- Category Management
- Participant Management

---

## API Features

- Secure JWT Authentication
- CRUD Operations
- Repository Pattern
- DTOs
- Exception Middleware
- Pagination Support

---

## Frontend Features

- Responsive UI
- Angular Routing
- Services for API Communication
- Component-Based Architecture
- Form Validation

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Rishi9100/Event-Management-System.git
```

### Backend

1. Open **EMS.sln** in Visual Studio.
2. Update the SQL Server connection string in `appsettings.json`.
3. Restore NuGet packages.
4. Run the Web API.

### Frontend

```bash
cd Frontend/ems
npm install
ng serve
```

Open:

```
http://localhost:4200
```

---

## Database

- SQL Server
- Configure the connection string in:

```
Backend/EMS/EMS.WebAPI/appsettings.json
```

---

## Future Enhancements

- Email Notifications
- File Uploads
- Event Reports
- Dashboard Analytics
- Docker Deployment
- Cloud Hosting

---

## Author

**Rishikesh Pagadala**

GitHub: https://github.com/Rishi9100

LinkedIn:(https://www.linkedin.com/in/pagadala-rishikesh-431932251)

---

## License

This project is developed for learning and portfolio purposes.

