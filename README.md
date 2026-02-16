# School Management System

A complete web-based School Management System built with Flask, SQLite, and Bootstrap 5. This application provides comprehensive management of students, teachers, classes, attendance, marks, and payment systems.

## Features

### 🔐 Authentication & Authorization
- User registration and login system
- Role-based access control (Admin, Teacher, Student)
- Secure password hashing
- Session management
- Profile editing

### 👨‍💼 Admin Dashboard
- **Student Management**: Add, edit, delete, and search students
- **Teacher Management**: Add, edit, delete, and manage teachers
- **Class Management**: Create and manage classes
- **Subject Management**: Add subjects to classes
- **Teacher-Subject Assignment**: Assign teachers to subjects
- **Reports & Analytics**: View system statistics and reports
- **Payment Tracking**: Monitor student payments

### 👨‍🏫 Teacher Dashboard
- **View Assigned Subjects**: See list of assigned subjects
- **Mark Attendance**: Daily attendance marking with status options (Present, Absent, Late, Sick)
- **Upload Marks/Results**: Enter student marks for exams
- **Class Notes**: Create and manage course materials
- **Student List**: View students in assigned classes
- **Attendance Reports**: View attendance statistics

### 👨‍🎓 Student Dashboard
- **View Profile**: Personal information and enrollment details
- **Attendance Status**: Track attendance with percentage calculation
- **View Results**: Check exam marks and grades
- **View Subjects**: See assigned subjects and teachers
- **Payment Status**: Check pending and paid fees
- **Download Reports**: Export attendance and results

### 💰 Payment System
- Record school fee payments
- Payment status tracking (Pending, Completed, Partial)
- Payment history with details
- Pending fees list
- Multiple payment methods support

### 📊 Attendance System
- Daily attendance marking
- Student-wise attendance reports
- Class-wise attendance statistics
- Attendance percentage calculation
- Attendance history viewing

### 🔔 Notifications
- Real-time notifications for users
- Notification panel
- Mark as read functionality
- Different notification types (Info, Warning, Success, Error)

## Technology Stack

### Backend
- **Framework**: Python Flask 2.3.3
- **Database**: SQLite3
- **ORM**: SQLAlchemy
- **Authentication**: Flask-Login
- **Forms**: Flask-WTF

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Bootstrap 5.1.3
- **JavaScript**: Vanilla JS with Bootstrap components
- **Icons**: Font Awesome 6.0.0

### Development
- Python 3.7+
- pip (Python package manager)

## Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager
- Virtual environment (recommended)

### Step 1: Clone the Repository
```bash
cd c:\Users\Hp\Desktop\school
```

### Step 2: Create Virtual Environment (Optional but Recommended)
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Initialize Database
The database will be created automatically when you run the application for the first time.

### Step 5: Run the Application
```bash
python app.py
```

The application will start at `http://localhost:5000`

## Default Login Credentials

### Admin Account
- **Username**: admin
- **Password**: admin123

## User Guide

### Admin Operations

#### Adding a Student
1. Go to **Students → Add New Student**
2. Fill in login credentials (Username, Password)
3. Enter personal information (Name, Email, Roll Number)
4. Add guardian details
5. Assign to a class
6. Click **Add Student**

#### Adding a Teacher
1. Go to **Teachers → Add New Teacher**
2. Fill in login credentials
3. Enter professional information (Employee ID, Qualification, Specialization)
4. Click **Add Teacher**

#### Creating a Class
1. Go to **Classes → Add New Class**
2. Enter class name
3. Set class capacity
4. Click **Add Class**

#### Adding Subjects
1. Go to **Subjects → Add New Subject**
2. Enter subject name and code
3. Select class
4. Click **Add Subject**

#### Assigning Teachers to Subjects
1. Go to **Subjects → Subject Assignment**
2. Select subject
3. Select teacher
4. Click **Assign**

### Teacher Operations

#### Marking Attendance
1. Go to **Attendance**
2. Select subject and date
3. Choose attendance status for each student
4. Add remarks if needed
5. Click **Save Attendance**

#### Uploading Marks
1. Go to **Marks**
2. Select subject
3. Choose exam type (Mid-Term, Final, Quiz, Assignment)
4. Enter marks for each student
5. Click **Save Marks**

#### Adding Class Notes
1. Go to **Notes → Add New Note**
2. Select class and subject
3. Enter title and content
4. Click **Add Note**

### Student Operations

#### Viewing Attendance
1. Go to **Dashboard**
2. Click **View Attendance**
3. See attendance records and percentage

#### Checking Results
1. Go to **Results**
2. View exam marks, grades, and overall performance

#### Checking Payment Status
1. Go to **Payment**
2. View pending and paid fees
3. Check payment history

## Database Schema

### Tables
- **users**: User authentication and profile information
- **students**: Student details and enrollment information
- **teachers**: Teacher details and professional information
- **classes**: Class information
- **subjects**: Subject details
- **attendance**: Daily attendance records
- **results**: Student exam marks and grades
- **payments**: Payment transactions and history
- **class_notes**: Teacher-created course materials
- **notifications**: User notifications
- **teacher_subject**: Association table for teacher-subject relationship

## API Endpoints

### Authentication
- `GET/POST /login` - User login
- `GET/POST /signup` - User registration
- `GET /logout` - User logout

### Admin
- `GET /admin/dashboard` - Admin dashboard
- `GET/POST /admin/students*` - Student management
- `GET/POST /admin/teachers*` - Teacher management
- `GET/POST /admin/classes*` - Class management
- `GET/POST /admin/subjects*` - Subject management
- `GET/POST /admin/subject-assignment` - Teacher-subject assignment
- `GET /admin/reports` - System reports

### Teacher
- `GET /teacher/dashboard` - Teacher dashboard
- `GET/POST /teacher/attendance` - Mark attendance
- `GET/POST /teacher/marks` - Upload marks
- `GET/POST /teacher/notes` - Manage class notes

### Student
- `GET /student/dashboard` - Student dashboard
- `GET /student/profile` - View profile
- `GET /student/attendance` - View attendance
- `GET /student/results` - View results
- `GET /student/subjects` - View subjects
- `GET /student/payment` - View payment status

## Features Usage Examples

### Marking Attendance for a Class
1. Teacher logs in
2. Navigates to Attendance section
3. Selects target subject and date
4. Marks attendance status for each student (Present/Absent/Late/Sick)
5. Adds remarks if needed
6. Saves the attendance record

### Recording Student Marks
1. Teacher logs in
2. Goes to Marks section
3. Selects subject and exam type
4. Enters marks (out of 100) for each student
5. System automatically calculates:
   - Percentage
   - Grade (A+, A, B, C, F)
6. Saves marks to database

### Checking Attendance Report
1. Student logs in
2. Views Dashboard (shows attendance summary)
3. Clicks on "View Attendance"
4. Sees all attendance records with:
   - Date of class
   - Subject name
   - Attendance status
   - Teacher remarks
   - Overall attendance percentage

## Customization

### Changing Application Settings
Edit `config.py` to modify:
- Database URI
- Session timeout
- Debug mode
- Secret key

### Adding New Roles
1. Add role to User model in `models.py`
2. Create role-specific decorators in `app.py`
3. Create role-specific templates
4. Add routes for new role

### Modifying Grading System
Edit the grade calculation logic in `/teacher/marks/save` route in `app.py`:
```python
if percentage >= 90:
    grade = 'A+'
# Modify thresholds as needed
```

## Security Considerations

1. **Password Security**: All passwords are hashed using Werkzeug security
2. **Session Management**: Flask-Login handles user sessions
3. **CSRF Protection**: WTForms provides CSRF token protection
4. **Input Validation**: All forms validate user input
5. **Role-Based Access**: Decorators ensure role-based access control

## Troubleshooting

### Database Issues
If you encounter database errors:
```bash
# Delete the existing database
rm school.db

# Restart the application to recreate it
python app.py
```

### Port Already in Use
If port 5000 is already in use:
```bash
# Change in app.py or run with different port
python app.py --port 5001
```

### Module Import Errors
Ensure all dependencies are installed:
```bash
pip install -r requirements.txt
```

## Performance Tips

1. **Database**: Consider using PostgreSQL for production
2. **Caching**: Implement Redis for session caching
3. **Pagination**: System uses pagination for large datasets
4. **Indexing**: Database indexes on frequently searched fields
5. **CDN**: Serve static files through CDN in production

## Future Enhancements

- Mobile app for iOS/Android
- SMS/Email notifications
- Advanced analytics and dashboards
- Integration with payment gateways
- Online exam system
- Student portal for document uploads
- Parent communication system
- Automated report generation
- Multi-language support

## License

This project is provided as-is for educational purposes.

## Support

For issues or questions:
1. Check the documentation
2. Review the code comments
3. Check browser console for JavaScript errors

## File Structure

```
school/
├── app.py                 # Main Flask application
├── models.py             # Database models
├── config.py             # Configuration settings
├── requirements.txt      # Python dependencies
├── school.db             # SQLite database
├── static/
│   ├── css/
│   │   └── style.css     # Custom styles
│   └── js/
│       └── script.js     # Frontend scripts
└── templates/
    ├── base.html         # Base template
    ├── login.html        # Login page
    ├── signup.html       # Registration page
    ├── profile.html      # User profile
    ├── notifications.html # Notifications
    ├── admin/
    │   ├── dashboard.html
    │   ├── students.html
    │   ├── teachers.html
    │   ├── classes.html
    │   ├── subjects.html
    │   ├── subject_assignment.html
    │   └── reports.html
    ├── teacher/
    │   ├── dashboard.html
    │   ├── attendance.html
    │   ├── marks.html
    │   └── notes.html
    └── student/
        ├── dashboard.html
        ├── profile.html
        ├── attendance.html
        ├── results.html
        ├── subjects.html
        └── payment.html
```

---

**Last Updated**: February 2026
**Version**: 1.0.0
"# shucayb" 
