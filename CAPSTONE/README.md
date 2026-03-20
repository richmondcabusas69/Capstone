# Student Information Management System - ASP.NET Core

A comprehensive student information management application built with C# and ASP.NET Core 8.0.

## Features

- ✅ **Add Students** - Register new students with ID, name, major, school year, and birth date
- ✅ **View Students** - Display all students in an organized table
- ✅ **Edit Students** - Update student information
- ✅ **Delete Students** - Remove student records with confirmation
- ✅ **Data Validation** - Prevent duplicate student IDs and validate all inputs
- ✅ **SQL Database** - Persistent data storage using SQL Server
- ✅ **Responsive Design** - Works on desktop and mobile devices
- ✅ **Modern UI** - Clean, professional interface with gradient background

## Tech Stack

- **Framework**: ASP.NET Core 8.0 MVC
- **Language**: C#
- **Database**: SQL Server (LocalDB)
- **ORM**: Entity Framework Core 8.0
- **Frontend**: Razor Views with CSS3
- **Validation**: Data annotations and client-side validation

## Prerequisites

- .NET 8.0 SDK or later
- Visual Studio 2022 or Visual Studio Code
- SQL Server (LocalDB comes with Visual Studio)

## Project Structure

```
StudentManagement/
├── Controllers/
│   └── StudentsController.cs         # Handles student CRUD operations
├── Models/
│   └── Student.cs                    # Student data model
├── Data/
│   └── ApplicationDbContext.cs       # Entity Framework DbContext
├── Views/
│   └── Students/
│       ├── Index.cshtml              # Student list view
│       ├── Create.cshtml             # Add student form
│       ├── Edit.cshtml               # Edit student form
│       └── Delete.cshtml             # Delete confirmation
├── Program.cs                        # Application startup configuration
├── appsettings.json                  # Configuration settings
└── StudentManagement.csproj          # Project file
```

## Installation & Setup

1. **Open the project**:
   ```bash
   cd c:\Users\Administrator\Documents\CAPSTONE
   ```

2. **Restore NuGet packages**:
   ```bash
   dotnet restore
   ```

3. **Create the database**:
   The database will be automatically created on first run with the default connection string pointing to LocalDB.
   
   If you need to use a different SQL Server instance, update the connection string in `appsettings.json`:
   ```json
   "ConnectionStrings": {
       "DefaultConnection": "Server=YOUR_SERVER;Database=StudentManagementDB;Integrated Security=true;"
   }
   ```

4. **Run the application**:
   ```bash
   dotnet run
   ```

5. **Open in browser**:
   Navigate to `https://localhost:5001` (or the port shown in console)

## Database Schema

### Students Table
```sql
CREATE TABLE Students (
    Id INT PRIMARY KEY IDENTITY(1,1),
    StudentId NVARCHAR(50) UNIQUE NOT NULL,
    Name NVARCHAR(100) NOT NULL,
    Major NVARCHAR(100) NOT NULL,
    SchoolYear NVARCHAR(50) NOT NULL,
    BirthDate DATETIME NOT NULL,
    CreatedDate DATETIME NOT NULL
);
```

## Usage

### Add a Student
1. Click "Add New Student" button
2. Fill in all required fields
3. Click "Add Student"

### View Students
- The Index page displays all registered students in a table
- Students are sorted by creation date (newest first)

### Edit a Student
1. Click "Edit" button next to the student
2. Modify the information
3. Click "Update Student"

### Delete a Student
1. Click "Delete" button next to the student
2. Confirm the deletion on the confirmation page
3. Student record is permanently removed

## Validation Rules

- **Student ID**: Required, unique, max 50 characters
- **Name**: Required, max 100 characters
- **Major**: Required, max 100 characters
- **School Year**: Required, must select from predefined options (1st-4th Year)
- **Birth Date**: Required, must be a valid date

## Error Handling

- Duplicate Student IDs are prevented with validation
- All database errors are logged using ILogger
- User-friendly error messages are displayed
- Validation errors show on the form

## Customization

### Change Database Connection
Edit `appsettings.json`:
```json
"ConnectionStrings": {
    "DefaultConnection": "Your_Connection_String_Here"
}
```

### Add More Student Fields
1. Update the `Student` model in `Models/Student.cs`
2. Modify the views to include new fields
3. The database schema will update automatically with EF Core

### Styling
- CSS is embedded in each Razor view
- Main colors: Purple (#667eea, #764ba2)
- Gradient background: Blue to Purple
- Responsive breakpoint: 768px

## Security Considerations

- ✅ SQL Injection prevention (using parameterized queries via EF Core)
- ✅ Cross-Site Scripting (XSS) protection (Razor encoding)
- ✅ Cross-Site Request Forgery (CSRF) protection (Anti-Forgery tokens)
- ✅ Input validation on both client and server
- ✅ HTTPS enabled in production

## Logging

Logging is configured to capture:
- Student creation/update/deletion events
- Error conditions
- Database operation failures

Check the console or Application Insights for logs.

## Troubleshooting

### Database Connection Issues
```bash
# Check if LocalDB is running
SqlLocalDB.exe info mssqllocaldb

# Reset LocalDB if needed
SqlLocalDB.exe stop mssqllocaldb
SqlLocalDB.exe start mssqllocaldb
```

### Port Already in Use
```bash
# Run on a different port
dotnet run --urls "https://localhost:7000"
```

### Build Issues
```bash
# Clean and rebuild
dotnet clean
dotnet build
```

## Future Enhancements

- [ ] Search and filter students
- [ ] Export to CSV/Excel
- [ ] Student class enrollment
- [ ] Grade tracking
- [ ] Email notifications
- [ ] API endpoints (REST)
- [ ] Authentication/Authorization
- [ ] Advanced reporting

## License

This project is created for educational purposes as part of a capstone project.

## Support

For issues or questions, refer to the following resources:
- [ASP.NET Core Documentation](https://docs.microsoft.com/aspnet/core)
- [Entity Framework Core](https://docs.microsoft.com/ef/core)
- [Razor Syntax](https://docs.microsoft.com/aspnet/core/mvc/views/razor)
