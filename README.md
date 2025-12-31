# Training Management System (TMS)

A comprehensive Training Management System built with ASP.NET Core 10 and Angular 17.

## Quick Start

### Using Startup Scripts (Recommended)

**Windows:**
```bash
.\start-dev.ps1
# or
start-dev.bat
```

**Linux/Mac:**
```bash
./start-dev.sh
```

### Manual Startup

**Terminal 1 - Backend:**
```bash
dotnet restore
dotnet build
dotnet run --project src/Tms.Web
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm install  # First time only
npm start
```

**Access:**
- Frontend: http://localhost:4200
- Backend API: https://localhost:7180
- Swagger: https://localhost:7180/swagger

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
| Node.js | 18.0.0 | 18.x LTS | https://nodejs.org/ |
| npm | 9.0.0 | Latest (comes with Node.js) | Included with Node.js |
| Entity Framework Tools | Latest | Latest | `dotnet tool install --global dotnet-ef` |
| SQL Server | 2019+ (optional) | 2022 (optional) | https://www.microsoft.com/sql-server |

#### Backend Requirements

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

#### Frontend Requirements

- **Node.js 18.0.0** or higher (LTS version recommended)
  - Download from: https://nodejs.org/
  - Verify installation: `node --version` (should show v18.x.x or higher)
  - Verify npm: `npm --version` (should show 9.x.x or higher)
  
- **npm** (comes with Node.js) or **yarn** (optional)

### Setup Instructions

#### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd TMS
```

#### Step 2: Backend Setup

1. **Restore NuGet packages:**
   ```bash
   dotnet restore
   ```

2. **Build the solution:**
   ```bash
   dotnet build
   ```

3. **Configure the database connection** (if using SQL Server instead of InMemory):
   - Open `src/Tms.Web/appsettings.json`
   - Update the connection string:
     ```json
     "ConnectionStrings": {
       "Sql": "Server=(localdb)\\mssqllocaldb;Database=TmsDb;Trusted_Connection=true;"
     }
     ```

4. **Run database migrations** (if using SQL Server):
   ```bash
   dotnet ef migrations add InitialCreate --project src/Tms.Infrastructure --startup-project src/Tms.Web
   dotnet ef database update --project src/Tms.Infrastructure --startup-project src/Tms.Web
   ```
   
   **Note:** The project is configured to use InMemory database by default, so migrations are optional.

5. **Run the backend application:**
   ```bash
   dotnet run --project src/Tms.Web
   ```
   
   The backend API will be available at:
   - HTTPS: `https://localhost:7180`
   - HTTP: `http://localhost:5218`
   - Swagger UI: `https://localhost:7180/swagger`

#### Step 3: Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```
   
   This will install all required packages including Angular CLI and dependencies.

3. **Configure the API URL:**
   - Open `src/environments/environment.ts`
   - Update the `apiUrl` to match your backend URL:
     ```typescript
     export const environment = {
       production: false,
       apiUrl: 'https://localhost:7180' // or 'http://localhost:5218' for HTTP
     };
     ```

4. **Start the frontend development server:**
   ```bash
   npm start
   ```
   
   The frontend will be available at: `http://localhost:4200`
   
   The application will automatically open in your default browser.

#### Step 4: Start the Application

**Start Backend:**
```bash
dotnet run --project src/Tms.Web
```

**Start Frontend (in a separate terminal):**
```bash
cd frontend
npm install  # First time only
npm start
```

#### Step 5: Verify Installation

1. **Backend Verification:**
   - Open `https://localhost:7180/swagger` in your browser
   - You should see the Swagger UI with all API endpoints
   - Test an endpoint (e.g., GET /api/courses)

2. **Frontend Verification:**
   - Open `http://localhost:4200` in your browser
   - You should see the TMS navigation bar
   - Navigate to different sections (Courses, Classes, etc.)

### Quick Start Options

#### Option 1: Use Startup Scripts (Recommended) ⭐

**Windows:**
```bash
# PowerShell
.\start-dev.ps1

# Or Command Prompt
start-dev.bat
```

**Linux/Mac:**
```bash
chmod +x start-dev.sh
./start-dev.sh
```

These scripts will:
- Check for required tools (.NET, Node.js, npm)
- Start backend in one window
- Start frontend in another window
- Show URLs for accessing both services

#### Option 2: Manual Startup

Start each service in separate terminals:

**Terminal 1 - Backend:**
```bash
dotnet run --project src/Tms.Web
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm install  # First time only
npm start
```

### Running the Project

#### Development Mode - Using Scripts (Recommended)

**Windows:**
```bash
.\start-dev.ps1
# or
start-dev.bat
```

**Linux/Mac:**
```bash
./start-dev.sh
```

#### Development Mode - Manual

**Terminal 1 - Backend:**
```bash
cd TMS
dotnet run --project src/Tms.Web
```

**Terminal 2 - Frontend:**
```bash
cd TMS/frontend
npm start
```

#### Production Build

**Build Backend:**
```bash
dotnet publish src/Tms.Web -c Release -o ./publish
```

**Build Frontend:**
```bash
cd frontend
npm run build
```

The production build will be in `frontend/dist/tms-frontend/`

### Troubleshooting

#### Backend Issues

- **Port already in use:**
  - Change ports in `src/Tms.Web/Properties/launchSettings.json`
  
- **Build errors:**
  - Run `dotnet clean` then `dotnet build`
  - Ensure all NuGet packages are restored: `dotnet restore`

- **CORS errors:**
  - CORS is already configured in `Program.cs`
  - Ensure the frontend URL matches the CORS configuration

#### Frontend Issues

- **'npm' is not recognized:**
  - **Install Node.js:** Download and install from https://nodejs.org/ (LTS version recommended)
  - **Add to PATH:** During installation, ensure "Add to PATH" option is checked
  - **Restart terminal/IDE:** After installation, close and reopen your terminal or IDE
  - **Verify installation:**
    ```bash
    node --version
    npm --version
    ```
  - **Manual start:** If auto-start fails, start frontend manually:
    ```bash
    cd frontend
    npm install  # First time only
    npm start
    ```

- **npm install fails:**
  - Clear npm cache: `npm cache clean --force`
  - Delete `node_modules` and `package-lock.json`, then run `npm install` again
  - Check internet connection
  - Try using a different registry: `npm config set registry https://registry.npmjs.org/`
  
- **Angular CLI not found:**
  - Install globally: `npm install -g @angular/cli@17`
  - Or use npx: `npx ng serve`

- **API connection errors:**
  - Verify backend is running
  - Check `environment.ts` has the correct API URL
  - Check browser console for CORS errors
  - Verify SSL certificate if using HTTPS (you may need to accept the self-signed certificate)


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

2. **Automatic Enrollment**: When a new class is created for a course that has active enrollment policies:
   - The system identifies all employees matching the policy criteria
   - Automatically enrolls them in the class
   - Handles capacity limits (places employees on waitlist if class is full)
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

## Frontend Application

The project includes an Angular frontend application located in the `frontend` directory.

### Frontend Features

- **Courses Management**: Create, edit, and archive courses with a user-friendly interface
- **Classes Management**: Schedule and manage training classes
- **Enrollments**: View and approve employee enrollments
- **Enrollment Policies**: Create and manage automated enrollment policies
- **Employees**: View employee information
- **Reports**: Generate compliance reports

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Update the API URL in `src/environments/environment.ts` to match your backend URL

4. Start the development server:
   ```bash
   npm start
   ```

5. Open your browser to `http://localhost:4200`

### Frontend Architecture

- **Angular 17** with standalone components
- **Bootstrap 5** for styling
- **RxJS** for reactive programming
- **HTTP Client** for API communication
- **Router** for navigation

See `frontend/README.md` for more details.

## Development

### Project Structure

```
TMS/
├── src/
│   ├── Tms.Domain/          # Domain entities and enums
│   ├── Tms.Application/     # CQRS with MediatR, business logic
│   ├── Tms.Infrastructure/  # EF Core, Quartz.NET, services
│   └── Tms.Web/             # ASP.NET Core API controllers
├── frontend/                # Angular frontend application
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/  # Angular components
│   │   │   ├── models/      # TypeScript models
│   │   │   └── services/    # API services
│   │   └── environments/   # Environment configuration
│   └── package.json
└── tests/                   # Unit and integration tests
```

### Common Commands

#### Backend Commands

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

#### Frontend Commands

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm start
# or
ng serve

# Build for production
npm run build
# or
ng build --configuration production

# Run tests (if configured)
npm test
```

### Development Workflow

1. **Start Backend:**
   - Run `dotnet run --project src/Tms.Web`
   - Backend runs on `https://localhost:7180`

2. **Start Frontend:**
   - Run `npm start` from `frontend` directory
   - Frontend runs on `http://localhost:4200`

3. **Access Application:**
   - Frontend: `http://localhost:4200`
   - Swagger API: `https://localhost:7180/swagger`

### Building for Production

#### Backend
```bash
dotnet publish src/Tms.Web -c Release -o ./publish
```

#### Frontend
```bash
cd frontend
npm run build
```

The production build output will be in `frontend/dist/tms-frontend/`

## License

Internal use only.

