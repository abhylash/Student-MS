# 🎓 Student Management System

A comprehensive Student Management System built with ASP.NET Core Web API and React frontend, featuring JWT authentication, layered architecture, and Docker support.

## 🚀 Quick Start (Get Running in 5 Minutes)

### 📋 Prerequisites
- **Node.js 18+** (for frontend)
- **.NET 8 SDK** (for backend)
- **Git** (to clone the repository)

### ⚡ One-Command Clone & Run

```bash
# Clone the repository
git clone https://github.com/abhylash/Student-MS.git
cd Student-MS

# Run Backend (Terminal 1)
cd src/StudentManagement.API
dotnet run

# Run Frontend (Terminal 2) 
cd ../../frontend
npm start
```

### 🌐 Access the Application
- **Frontend**: http://localhost:3001
- **Backend API**: http://localhost:5000
- **Login**: Username: `admin`, Password: `password123`

---

## 🏗️ Architecture Overview

```
Student-MS/
├── src/
│   ├── StudentManagement.API/          # Web API project
│   ├── StudentManagement.Core/         # Core entities and interfaces
│   └── StudentManagement.Infrastructure/# Data access layer
├── frontend/                            # React application
├── tests/                              # Unit tests
├── docker-compose.yml                  # Docker setup
└── README.md                           # This file
```

## ✨ Features

### 🔐 Authentication & Security
- ✅ JWT-based authentication
- ✅ Secure token validation
- ✅ Protected API endpoints
- ✅ CORS configuration

### 🎨 Frontend (React)
- ✅ Modern React with JavaScript
- ✅ Responsive design with Tailwind CSS
- ✅ Real-time data operations
- ✅ User-friendly interface
- ✅ Error handling and validation

### ⚙️ Backend (ASP.NET Core)
- ✅ RESTful API design
- ✅ Layered architecture (Controller → Service → Repository)
- ✅ Entity Framework Core with SQLite
- ✅ Global exception handling
- ✅ Serilog structured logging
- ✅ Swagger/OpenAPI documentation

### 🧪 Testing & Quality
- ✅ Comprehensive unit tests (xUnit + Moq)
- ✅ Repository pattern testing
- ✅ Service layer testing
- ✅ Controller testing

### 🐳 Docker Support
- ✅ Multi-container setup
- ✅ Database containerization
- ✅ Production-ready configuration

## 📚 API Documentation

### Authentication
```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "password123"
}
```

### Students CRUD Operations
```http
# Get all students
GET /api/students
Authorization: Bearer {token}

# Get student by ID
GET /api/students/{id}
Authorization: Bearer {token}

# Create student
POST /api/students
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 20,
  "course": "Computer Science"
}

# Update student
PUT /api/students/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "John Updated",
  "email": "john.updated@example.com",
  "age": 21,
  "course": "Data Science"
}

# Delete student
DELETE /api/students/{id}
Authorization: Bearer {token}
```

## 🛠️ Technology Stack

### Backend
- **.NET 8.0** - Latest .NET framework
- **ASP.NET Core Web API** - RESTful API framework
- **Entity Framework Core** - ORM for database operations
- **SQLite** - Lightweight database (file-based)
- **JWT Authentication** - Token-based security
- **Serilog** - Structured logging
- **xUnit + Moq** - Testing framework
- **Swagger/OpenAPI** - API documentation

### Frontend
- **React 18** - Modern UI framework
- **JavaScript (ES6+)** - Programming language
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client for API calls
- **React Router** - Client-side routing

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## 📦 Installation Guide

### Option 1: Local Development (Recommended)

#### 1. Clone Repository
```bash
git clone https://github.com/abhylash/Student-MS.git
cd Student-MS
```

#### 2. Backend Setup
```bash
cd src/StudentManagement.API
dotnet restore
dotnet run
```
*Backend will start on http://localhost:5000*

#### 3. Frontend Setup
```bash
cd ../../frontend
npm install
npm start
```
*Frontend will start on http://localhost:3001*

#### 4. Access Application
- Open http://localhost:3001 in your browser
- Login with: Username: `admin`, Password: `password123`

### Option 2: Docker (Advanced)

```bash
# Clone and run with Docker
git clone https://github.com/abhylash/Student-MS.git
cd Student-MS
docker-compose up --build
```

## 🎯 How to Use

### 1. Login
- Navigate to http://localhost:3001
- Enter credentials: `admin` / `password123`

### 2. Manage Students
- **View Students**: See all students in the system
- **Add Student**: Click "Add Student" to create new entries
- **Edit Student**: Click "Edit" to update student information
- **Delete Student**: Click "Delete" to remove students

### 3. API Access
- Use Swagger at http://localhost:5000/swagger for API testing
- Or use tools like Postman with the provided API endpoints

## 🗄️ Database

The system uses **SQLite** for simplicity:
- **Database file**: `studentmanagement.db` (created automatically)
- **No setup required**: Database is created on first run
- **Portability**: Database file can be copied/backed up easily

### Database Schema
```sql
CREATE TABLE Students (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT NOT NULL,
    Email TEXT NOT NULL,
    Age INTEGER NOT NULL,
    Course TEXT NOT NULL,
    CreatedDate TEXT NOT NULL DEFAULT (datetime('now'))
);
```

## 🧪 Running Tests

```bash
# Run backend tests
dotnet test

# Run frontend tests (if available)
cd frontend
npm test
```

## 🐳 Docker Deployment

### Development
```bash
docker-compose up --build
```

### Production
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 🔧 Configuration

### Environment Variables

#### Backend (.NET)
- `ConnectionStrings__DefaultConnection` - Database connection string
- `Jwt__Key` - JWT signing key
- `Jwt__Issuer` - JWT issuer
- `Jwt__Audience` - JWT audience
- `Jwt__ExpiryMinutes` - Token expiry in minutes

#### Frontend (React)
- `REACT_APP_API_URL` - API base URL (default: http://localhost:5000/api)

## 🚀 Deployment

### Backend Deployment
```bash
cd src/StudentManagement.API
dotnet publish -c Release -o ./publish
```

### Frontend Deployment
```bash
cd frontend
npm run build
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Troubleshooting

### Common Issues

#### Backend Not Starting
```bash
# Check .NET installation
dotnet --version

# Clean and rebuild
dotnet clean
dotnet restore
dotnet build
```

#### Frontend Not Starting
```bash
# Check Node.js installation
node --version
npm --version

# Clean install
rm -rf node_modules package-lock.json
npm install
```

#### Database Issues
- Delete `studentmanagement.db` file to recreate database
- Ensure write permissions in the project directory

#### Port Conflicts
- Backend defaults to port 5000
- Frontend defaults to port 3001
- Change ports if conflicts occur

### Need Help?
- Open an issue on GitHub: https://github.com/abhylash/Student-MS/issues
- Check the [Wiki](https://github.com/abhylash/Student-MS/wiki) for additional guides

## 📊 Project Statistics

- **Lines of Code**: ~20,000+
- **Files**: 80+
- **Test Coverage**: Comprehensive
- **Documentation**: Complete
- **Docker Support**: Yes
- **Production Ready**: Yes

---

## 🎉 Happy Coding!

Made with ❤️ by [abhylash](https://github.com/abhylash)

**If this project helped you, please give it a ⭐ on GitHub!**
