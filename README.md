# Student Result Management System

A web-based application for managing students, subjects and examination results. Staff enter marks, the system calculates percentage, grade and GPA automatically, and students log in to view their own results and print a result card.

**Final Year Project** – Department of Information Technology, Faculty of Computing, The Islamia University of Bahawalpur

- **Student:** Abdul Waheed (S23BINFT1M01049)
- **Supervisor:** Dr. Rizwan Ali Shah

## Features

- Secure login and logout with role-based access (Admin, Teacher, Student)
- Student management: add, edit, delete, search by name or roll number, filter by class
- Subject management: code, class, total marks, credit hours
- Marks entry for mid-term, final, quiz and assignment exams
- Validation: marks cannot exceed the subject total, duplicate results are rejected, unique e-mail and roll number
- Automatic percentage, grade and GPA calculation; CGPA on the result card
- Filter results by student, subject, exam type and session
- Printable result card (Print / Save as PDF) showing overall percentage, CGPA and PASS/FAIL
- Role-specific dashboards (statistics for staff, academic overview for students)
- Students can see only their own results; unauthorised access returns a 403 page

## Technologies Used

| Part | Technology |
|---|---|
| Backend | PHP 8.2+, Laravel 11 (MVC) |
| Database | MySQL |
| Frontend | Blade templates, Tailwind CSS, JavaScript |
| Build tools | Composer, npm, Vite |
| Local server | XAMPP (Apache + MySQL) or `php artisan serve` |

## Grading Scale

| Percentage | Grade | GPA |
|---|---|---|
| 90 – 100 | A+ | 4.0 |
| 80 – 89 | A | 4.0 |
| 70 – 79 | B | 3.0 |
| 60 – 69 | C | 2.0 |
| 50 – 59 | D | 1.0 |
| below 50 | F | 0.0 |

## Security

Bcrypt password hashing, CSRF protection, session regeneration on login, login rate limiting (5 failed attempts, then a 60-second block), role middleware, security response headers, and server-side validation of all input.

## Installation

**Requirements:** XAMPP, PHP 8.2+, Composer, Node.js and npm, internet connection for the first install.

1. Start **MySQL** in the XAMPP Control Panel.
2. Open `http://localhost/phpmyadmin` and create an empty database named `student_result_db`.
3. Copy the project folder to `C:\xampp\htdocs\student-result-system`.
4. Double-click **INSTALL.bat**. It installs the PHP and npm packages, generates the app key, runs the migrations and seeder, and builds the CSS/JS.
5. Run `php artisan serve` and open `http://127.0.0.1:8000`.

## Demo Accounts

| Role | E-mail | Password |
|---|---|---|
| Admin | admin@school.com | password |
| Teacher | teacher@school.com | password |
| Student | student@school.com | password |

These are for demonstration only. Change them before real use.

## Project Structure

```
app/Http/Controllers/   Auth, Dashboard, Student, Subject, Result controllers
app/Http/Middleware/    RoleMiddleware, SecurityHeaders
app/Models/             User, Student, Subject, Result, Teacher
database/migrations/    users, students, subjects, results, sessions
database/seeders/       demo data
resources/views/        Blade views (auth, dashboard, students, subjects, results, layouts, errors)
routes/web.php          application routes
```

## Current Limitations

- Attendance management is not implemented in this release.
- Admin and teacher accounts are created by the seeder (no management screen yet).
- No self-registration and no e-mail password reset.
- PDF export uses the browser's Print / Save as PDF.

## Future Work

- Face-recognition attendance using OpenCV, linked to student records and reports
- Attendance reports and shortage alerts
- Teacher/admin management screens, password reset, result notifications
- Analytics and charts, server-side PDF export, mobile-friendly layout
