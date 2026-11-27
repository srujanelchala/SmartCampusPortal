# Smart Campus Service Portal

ASP.NET Core MVC project for campus service requests, status tracking, and campus notices.

## Features
- Student registration and login
- Student service requests and status tracking
- Admin dashboard to update request status and remarks
- Admin campus notice publishing
- Password hashing using PBKDF2

## Project files
Controllers: AccountController, AdminController, HomeController, StudentController
Data: CampusDbContext, DbSeeder
Models: PortalUser, ServiceRequest, CampusNotice, ViewModels
Services: PasswordService
Views: Account, Admin, Home, Student, Shared

## Setup note
This archive contains the code extracted/transcribed from the Practical 11 document. Create an ASP.NET Core MVC project in Visual Studio and copy these folders/files into it. Configure the database provider and connection string, register the DbContext and session in `Program.cs`, and run EF Core migrations before running the project.

Demo credentials shown in the source document:
- Student: `student@campus.com` / `Student@123`
- Admin: `admin@campus.com` / `Admin@123`

These are demonstration credentials; change them before deployment.
