# Student Management System

A comprehensive Student Management System built with ASP.NET Core Web API and React frontend, featuring JWT authentication, layered architecture, and Docker support.

## 🚀 Features

### Backend (ASP.NET Core Web API)
- ✅ **CRUD Operations**: Create, Read, Update, Delete students
- ✅ **JWT Authentication**: Secure token-based authentication
- ✅ **Layered Architecture**: Clean separation of concerns (Controller, Service, Repository)
- ✅ **Global Exception Handling**: Centralized error handling middleware
- ✅ **Logging**: Serilog integration for structured logging
- ✅ **API Documentation**: Swagger/OpenAPI documentation
- ✅ **Database**: SQL Server with Entity Framework Core
- ✅ **Unit Testing**: Comprehensive test coverage with xUnit and Moq

### Frontend (React)
- ✅ **Modern UI**: React with TypeScript and Tailwind CSS
- ✅ **Authentication**: Login/logout functionality with JWT
- ✅ **CRUD Interface**: Full student management interface
- ✅ **Responsive Design**: Mobile-friendly UI
- ✅ **Error Handling**: User-friendly error messages

### DevOps
- ✅ **Docker**: Containerized application with docker-compose
- ✅ **Database**: SQL Server container
- ✅ **Development Environment**: Easy setup with docker-compose

## 🏗️ Architecture

```
student-MS/
├── src/
│   ├── StudentManagement.API/          # Web API project
│   │   ├── Controllers/                # API controllers
│   │   ├── Services/                   # Business logic
│   │   ├── Middleware/                 # Custom middleware
│   │   ├── Extensions/                 # Service extensions
│   │   └── Dtos/                       # Data transfer objects
│   ├── StudentManagement.Core/         # Core entities and interfaces
│   │   ├── Entities/                   # Domain entities
│   │   └── Interfaces/                 # Repository and service interfaces
│   └── StudentManagement.Infrastructure/# Data access layer
│       ├── Data/                       # DbContext
│       └── Repositories/               # Repository implementations
├── tests/
│   └── StudentManagement.API.Tests/    # Unit tests
├── frontend/                            # React application
├── docker-compose.yml                   # Docker orchestration
└── README.md                           # This file
```

## 🛠️ Technology Stack

### Backend
- **.NET 8.0**
- **ASP.NET Core Web API**
- **Entity Framework Core**
- **SQL Server**
- **JWT Authentication**
- **Serilog**
- **Swagger/OpenAPI**
- **xUnit** (Testing)
- **Moq** (Testing)

### Frontend
- **React 18**
- **TypeScript**
- **Tailwind CSS**
- **Axios** (HTTP client)
- **React Router** (Routing)

### DevOps
- **Docker**
- **Docker Compose**

## 📋 Prerequisites

- **.NET 8.0 SDK**
- **Node.js 18+**
- **Docker & Docker Compose**
- **SQL Server** (if running locally without Docker)

## 🚀 Quick Start

### Option 1: Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd student-MS
   ```

2. **Build and run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

3. **Access the application**
   - Frontend: http://localhost:3000
   - API: http://localhost:5000
   - Swagger: http://localhost:5000/swagger

4. **Login credentials**
   - Username: `admin`
   - Password: `password123`

### Option 2: Local Development

#### Backend Setup

1. **Navigate to the solution directory**
   ```bash
   cd student-MS
   ```

2. **Restore NuGet packages**
   ```bash
   dotnet restore
   ```

3. **Update database connection string**
   Edit `src/StudentManagement.API/appsettings.json`:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Database=StudentManagementDB;Trusted_Connection=true;TrustServerCertificate=true;"
     }
   }
   ```

4. **Create and apply database migrations**
   ```bash
   cd src/StudentManagement.API
   dotnet ef migrations add InitialCreate
   dotnet ef database update
   ```

5. **Run the API**
   ```bash
   dotnet run
   ```

#### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

## 📚 API Documentation

### Authentication
- **POST** `/api/auth/login` - Login and get JWT token

### Students
- **GET** `/api/students` - Get all students
- **GET** `/api/students/{id}` - Get student by ID
- **POST** `/api/students` - Create new student
- **PUT** `/api/students/{id}` - Update student
- **DELETE** `/api/students/{id}` - Delete student

### Example API Requests

#### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password123"}'
```

#### Get All Students (with JWT)
```bash
curl -X GET http://localhost:5000/api/students \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### Create Student (with JWT)
```bash
curl -X POST http://localhost:5000/api/students \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"name":"John Doe","email":"john@example.com","age":20,"course":"Computer Science"}'
```

## 🧪 Testing

### Run Backend Tests
```bash
dotnet test
```

### Run Frontend Tests
```bash
cd frontend
npm test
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
- `REACT_APP_API_URL` - API base URL

### Database Schema

**Students Table**
- `Id` (int, Primary Key)
- `Name` (nvarchar(100), Required)
- `Email` (nvarchar(100), Required)
- `Age` (int, Required)
- `Course` (nvarchar(100), Required)
- `CreatedDate` (datetime2, Default: UTC)

## 🐳 Docker Commands

### Build and Run
```bash
docker-compose up --build
```

### Run in Background
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### View Logs
```bash
docker-compose logs -f
```

### Clean Up
```bash
docker-compose down -v --remove-orphans
```

## 📝 Development Notes

### Code Quality
- Clean Architecture principles
- Dependency Injection
- Async/Await patterns
- Input validation
- Error handling
- Logging

### Security
- JWT authentication
- Password hashing (in production)
- CORS configuration
- Input validation
- SQL injection prevention (EF Core)

### Performance
- Async database operations
- Efficient queries
- Proper indexing
- Connection pooling

## 🚀 Deployment

### Docker Production
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Manual Deployment
1. Build API: `dotnet publish -c Release`
2. Build Frontend: `npm run build`
3. Configure production database
4. Set environment variables
5. Deploy to hosting platform

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check SQL Server is running
   - Verify connection string
   - Ensure firewall allows connection

2. **JWT Token Issues**
   - Check token is not expired
   - Verify Authorization header format
   - Ensure correct JWT configuration

3. **Docker Issues**
   - Clear Docker cache: `docker system prune`
   - Rebuild containers: `docker-compose up --build --force-recreate`

4. **Frontend Build Issues**
   - Clear node_modules: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

## 📞 Support

For support and questions, please open an issue in the repository.
