# Interview App - Setup Instructions

## Prerequisites
1. Node.js (v14 or higher)
2. PostgreSQL (v12 or higher)

## Setup Steps

### 1. Install Dependencies
```
bash
cd "c:/Users/DELL/OneDrive/Desktop/interview app"
npm install
```

### 2. Configure Database
Make sure PostgreSQL is running and create a database:
```
sql
CREATE DATABASE interview_app;
```

### 3. Update .env File
Edit the `.env` file with your database credentials:
```
DB_USER=your_postgres_username
DB_PASSWORD=your_postgres_password
```

### 4. Start the Server
```
bash
npm start
```

The server will start on http://localhost:3000

### 5. Access the Application
- **Login Page**: http://localhost:3000/index.html
- **Admin Panel**: Use admin@interviewapp.com / admin123

## Features
- ✅ User Registration & Login
- ✅ Mock Test with Timer
- ✅ Multiple Categories (Technical, HR, Aptitude)
- ✅ Score Tracking & History
- ✅ Admin Panel with User Management
- ✅ AI Question Generator (requires OpenAI API key)

## Default Admin Credentials
- Email: admin@interviewapp.com
- Password: admin123

## Project Structure
```
interview app/
├── index.html          # Login/Register page
├── dashboard.html      # User dashboard
├── test.html          # Mock test interface
├── admin.html         # Admin panel
├── server.js          # Backend server
├── package.json       # Dependencies
├── .env              # Environment variables
├── css/
│   └── style.css    # Styles
├── js/
│   └── main.js      # Frontend JavaScript
└── SPEC.md          # Specification document
