# Training Management System (TMS)

A comprehensive Training Management System built with ASP.NET Core 10 and SQL Server.

## Quick Start

```bash
# Restore packages
dotnet restore

# Build solution
dotnet build

# Run the application
dotnet run --project src/Tms.Web
```

**Access:**
- Backend API: https://localhost:7180
- Swagger UI: https://localhost:7180/swagger

## Architecture

- **Clean Architecture** with separation of concerns:
  - `Tms.Domain` - Domain entities and enums
  - `Tms.Application` - CQRS with MediatR, business logic
  - `Tms.Infrastructure` - EF Core, Quartz.NET, email, external services
  - `Tms.Web` - ASP.NET Core MVC/Razor Pages, API controllers

## Features

### MVP Features
- Course management (CRUD, prerequisites, validity periods)
- Class scheduling with capacity and waitlist
- Employee enrollment (manual and automated policy-based)
- **Automated Enrollment Policies** - Define policies to automatically enroll employees based on departments, job titles, or specific employees
- Attendance tracking
- Assessments with question banks
- Reporting and exports (CSV/XLSX)
- Notifications (email/in-app)
- Audit logging

## Getting Started

### Required Tools and Versions

Before you begin, ensure you have the following tools installed:

| Tool | Minimum Version | Recommended Version | Download/Install |
|------|----------------|---------------------|------------------|
| .NET SDK | 10.0 | 10.0 (latest) | https://dotnet.microsoft.com/download/dotnet/10.0 |
| Entity Framework Tools | Latest | Latest | `dotnet tool install --global dotnet-ef` |
| SQL Server | 2019+ (optional) | 2022 (optional) | https://www.microsoft.com/sql-server |

#### Prerequisites

- **.NET SDK 10.0** or higher
  - Download from: https://dotnet.microsoft.com/download/dotnet/10.0
  - Verify installation: `dotnet --version` (should show 10.x.x)
  
- **Entity Framework Core Tools** (for database migrations)
  - Install: `dotnet tool install --global dotnet-ef`
  - Verify: `dotnet ef --version`
  
- **SQL Server 2019+** or **SQL Server LocalDB** (optional)
  - The project uses InMemory database by default
  - Only needed if you want to use SQL Server instead
  
- **IDE** (choose one):
  - **Visual Studio 2022** (recommended) - https://visualstudio.microsoft.com/
  - **VS Code** with C# extension - https://code.visualstudio.com/

### Setup Instructions

#### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd TMS
```

#### Step 2: Restore and Build

1. **Restore NuGet packages:**
   ```bash
   dotnet restore
   ```

2. **Build the solution:**
   ```bash
   dotnet build
   ```

#### Step 3: Configure Database (Optional)

If you want to use SQL Server instead of InMemory database:

1. **Update connection string:**
   - Open `src/Tms.Web/appsettings.json`
   - Update the connection string:
     ```json
     "ConnectionStrings": {
       "Sql": "Server=(localdb)\\mssqllocaldb;Database=TmsDb;Trusted_Connection=true;"
     }
     ```

2. **Run database migrations:**
   ```bash
   dotnet ef migrations add InitialCreate --project src/Tms.Infrastructure --startup-project src/Tms.Web
   dotnet ef database update --project src/Tms.Infrastructure --startup-project src/Tms.Web
   ```
   
   **Note:** The project is configured to use InMemory database by default, so migrations are optional.

#### Step 4: Run the Application

```bash
dotnet run --project src/Tms.Web
```

The backend API will be available at:
- HTTPS: `https://localhost:7180`
- HTTP: `http://localhost:5218`
- Swagger UI: `https://localhost:7180/swagger`

#### Step 5: Verify Installation

1. **Open Swagger UI:**
   - Navigate to `https://localhost:7180/swagger` in your browser
   - You should see the Swagger UI with all API endpoints
   - Test an endpoint (e.g., GET /api/courses)

2. **Test API endpoints:**
   - Use Swagger UI to test endpoints interactively
   - Or use tools like Postman, curl, or any HTTP client

## Database

The database uses multiple schemas:
- `people` - Employees, Departments, Job Titles
- `catalog` - Courses, Prerequisites, Equivalencies, Completions
- `policy` - Assignment Rules, Training Enrollment Policies
- `class` - Classes, Enrollments, Attendance
- `assess` - Assessments, Questions, Attempts
- `ops` - Audit Events, Notifications, HR Sync Logs

Temporal tables are enabled for:
- Course
- Class
- Enrollment
- Attendance
- Attempt

## API Endpoints

### Courses
- `GET /api/courses` - List courses (with search and archive filter)
- `POST /api/courses` - Create course
- `PUT /api/courses/{id}` - Update course
- `DELETE /api/courses/{id}` - Archive course

### Classes
- `GET /api/classes` - List classes (with filters)
- `POST /api/classes` - Create class

### Enrollments
- `POST /api/enrollments` - Enroll in class
- `POST /api/enrollments/{id}/approve` - Approve enrollment

### Enrollment Policies
- `GET /api/enrollmentpolicies` - List enrollment policies (with optional courseId and isActive filters)
- `POST /api/enrollmentpolicies` - Create enrollment policy

### Employees
- `GET /api/employees` - List all employees

### Departments
- `GET /api/departments` - List all departments

### Job Titles
- `GET /api/jobtitles` - List all job titles

### Attendance
- `POST /api/attendance` - Mark attendance

### Assessments
- `POST /api/assessments` - Create assessment
- `POST /api/assessments/{id}/questions` - Add question
- `POST /api/assessments/{id}/start` - Start attempt
- `POST /api/assessments/attempts/{id}/submit` - Submit attempt

### Reports
- `GET /api/reports/compliance` - Get compliance report

### Exports
- `GET /api/exports/compliance/csv` - Export compliance to CSV
- `GET /api/exports/compliance/xlsx` - Export compliance to XLSX

## Enrollment Policies

The Training Enrollment Policy system allows you to automatically enroll employees in classes based on predefined criteria. This eliminates the need for manual enrollment when creating new classes.

### How It Works

1. **Create an Enrollment Policy**: Define a policy that specifies:
   - Which course the policy applies to
   - Criteria for automatic enrollment:
     - **Departments**: All employees in specified departments
     - **Job Titles**: All employees with specified job titles
     - **Specific Employees**: Individual employees by ID
   - Effective dates (when the policy is active)
   - Auto-enroll flag (enable/disable automatic enrollment)

2. **Automatic Enrollment**: 
   - **When a policy is created**: Eligible employees are automatically enrolled in all existing scheduled classes for that course
   - **When a new class is created**: Employees matching active policies are automatically enrolled
   - The system handles capacity limits (places employees on waitlist if class is full)
   - Logs the enrollment process

### Policy Matching Logic

- Employees match a policy if they meet **any** of the specified criteria (OR logic):
  - Belong to any specified department, OR
  - Have any specified job title, OR
  - Are in the specific employee list
- Multiple policies can apply to the same course (union of all matches)
- Only **active employees** are enrolled
- Employees already enrolled are skipped to avoid duplicates

### Example: Creating an Enrollment Policy

```json
POST /api/enrollmentpolicies
{
  "courseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Safety Training for All Staff",
  "description": "Auto-enroll all employees in IT and HR departments in safety training",
  "isActive": true,
  "autoEnroll": true,
  "effectiveFrom": "2024-01-01T00:00:00Z",
  "effectiveTo": null,
  "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "departmentIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "3fa85f64-5717-4562-b3fc-2c963f66afa7"
  ],
  "jobTitleIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa8"
  ],
  "employeeIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa9"
  ]
}
```

### Use Cases

- **Mandatory Training**: Automatically enroll all employees in required compliance training
- **Department-Specific Training**: Enroll all members of specific departments in relevant courses
- **Role-Based Training**: Enroll employees with specific job titles in role-appropriate training
- **Onboarding**: Automatically enroll new hires in orientation classes
- **Recurring Training**: Set up policies for annual training requirements

### Benefits

- **Time Savings**: Eliminates manual enrollment for large groups
- **Consistency**: Ensures all eligible employees are enrolled
- **Flexibility**: Combine multiple criteria (departments, job titles, individuals)
- **Automatic**: Works seamlessly when new classes are created
- **Scalable**: Handles enrollment for hundreds of employees efficiently

## Development

### Project Structure

```
TMS/
├── src/
│   ├── Tms.Domain/          # Domain entities and enums
│   ├── Tms.Application/     # CQRS with MediatR, business logic
│   ├── Tms.Infrastructure/  # EF Core, Quartz.NET, services
│   └── Tms.Web/             # ASP.NET Core API controllers
└── tests/                   # Unit and integration tests
```

### Common Commands

```bash
# Restore packages
dotnet restore

# Build solution
dotnet build

# Run backend
dotnet run --project src/Tms.Web

# Run tests
dotnet test

# Clean solution
dotnet clean

# Add new migration
dotnet ef migrations add MigrationName --project src/Tms.Infrastructure --startup-project src/Tms.Web

# Update database
dotnet ef database update --project src/Tms.Infrastructure --startup-project src/Tms.Web
```

### Development Workflow

1. **Start Backend:**
   ```bash
   dotnet run --project src/Tms.Web
   ```
   - Backend runs on `https://localhost:7180`
   - Swagger UI available at `https://localhost:7180/swagger`

2. **Access Application:**
   - Swagger API: `https://localhost:7180/swagger`
   - Use Swagger UI to test endpoints interactively

### Building for Production

```bash
dotnet publish src/Tms.Web -c Release -o ./publish
```

The production build output will be in `./publish/`

### Troubleshooting

#### Backend Issues

- **Port already in use:**
  - Change ports in `src/Tms.Web/Properties/launchSettings.json`
  
- **Build errors:**
  - Run `dotnet clean` then `dotnet build`
  - Ensure all NuGet packages are restored: `dotnet restore`

- **CORS errors:**
  - CORS is configured in `Program.cs` to allow all origins in development
  - For production, update CORS policy to restrict allowed origins

- **Database issues:**
  - The project uses InMemory database by default
  - If using SQL Server, ensure connection string is correct
  - Run migrations if using SQL Server: `dotnet ef database update`

## License

Internal use only.
