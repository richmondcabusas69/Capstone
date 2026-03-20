# 🚀 Quick Start Guide - Student Management System

## Getting Started in 3 Steps

### Step 1: Install Dependencies
Open PowerShell/Terminal in the project directory and run:
```powershell
dotnet restore
```

### Step 2: Build the Project
```powershell
dotnet build
```

### Step 3: Run the Application
```powershell
dotnet run
```

The application will start and display something like:
```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:7001
      Now listening on: http://localhost:5000
```

## Access the Application

Open your browser and go to:
- **HTTPS**: `https://localhost:7001/Students`
- **HTTP**: `http://localhost:5000/Students`

The student management home page will load!

## What You Can Do

✅ **Add Students** - Fill the form and submit     
✅ **View Students** - See all students in a table     
✅ **Edit Students** - Click Edit to modify a student     
✅ **Delete Students** - Click Delete to remove a student     

## Database

The SQL Server LocalDB database is automatically created on first run:
- **Database Name**: `StudentManagementDB`
- **Location**: Your LocalDB instance

## Project Files Explained

| File | Purpose |
|------|---------|
| `Program.cs` | Application startup & configuration |
| `appsettings.json` | Database connection string |
| `StudentManagement.csproj` | Project configuration & NuGet packages |
| `Models/Student.cs` | Student data model |
| `Data/ApplicationDbContext.cs` | Database context (Entity Framework) |
| `Controllers/StudentsController.cs` | Handles all student operations |
| `Views/Students/*.cshtml` | UI pages (Razor templates) |

## Common Tasks

### Change the Port
Edit `Properties/launchSettings.json` and modify the `applicationUrl` property.

### Use a Different Database
Update the connection string in `appsettings.json`:
```json
"ConnectionStrings": {
    "DefaultConnection": "Server=SERVER_NAME;Database=StudentManagementDB;Integrated Security=true;"
}
```

### View Database Content
Use SQL Server Management Studio or Visual Studio:
1. Connect to `(localdb)\mssqllocaldb`
2. Open database `StudentManagementDB`
3. Browse the `Students` table

### Stop the Application
Press `Ctrl+C` in the terminal.

## Troubleshooting

**Port 5000/7001 already in use?**
```powershell
dotnet run --urls "https://localhost:7050;http://localhost:5050"
```

**Database errors?**
```powershell
# Reset LocalDB
SqlLocalDB.exe stop mssqllocaldb
SqlLocalDB.exe start mssqllocaldb
dotnet run
```

**Build fails?**
```powershell
dotnet clean
dotnet build
```

## Next Steps

1. ✅ Run the application
2. ✅ Add some test students
3. ✅ Try editing and deleting
4. ✅ Check the database in SSMS
5. ✅ Read README.md for advanced features

## Questions?

Refer to the full documentation in `README.md`

---

**Happy coding! 💻**
