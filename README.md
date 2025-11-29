# Student Performance & Learning Dashboard

A comprehensive frontend-only student performance tracking and learning management system built with **Vite + React**.

## Features

### 🔐 Authentication
- **Admin Login**: Username: `admin`, Password: `1234`
  - 6-character alphanumeric captcha
  - Show/hide password toggle
- **Student Signup**: 
  - Unique roll number validation
  - Strong password requirements (min 6 chars, at least one number)
  - Security question for password recovery
- **Student Login**: 
  - Roll number and password authentication
  - Captcha verification
- **Forgot Password**: 
  - Multi-step recovery using security question

### 👨‍💼 Admin Dashboard
- **PDF Management**: Upload, view, and delete PDFs (notes, materials, question papers)
- **Student Doubts**: View and resolve student-submitted doubts
- **Quiz Creation**: Create quizzes with multiple questions and options
- **Attendance Management**: Update student attendance subject-wise
- **Marks Management**: Add previous exam marks
- **Timetable Management**: Upload upcoming exam timetable
- **Leaderboard**: View student rankings based on marks

### 👨‍🎓 Student Dashboard
- **Overview**: 
  - Attendance percentage
  - Average marks
  - Predicted rank
  - Topics completed
  - Personalized suggestions
- **Attendance**: Subject-wise attendance with trend charts
- **Marks**: Previous exam marks with trend visualization
- **Timetable**: Upcoming exam schedule
- **Quizzes**: Attempt teacher-created quizzes
- **Mock Tests**: Practice with random MCQs (10-minute timer)
- **Topic Tracker**: Track topic completion (every 4 topics unlocks a test)
- **Doubts**: Submit questions to admin
- **Test Feedback**: Provide feedback on test difficulty
- **Activity Log**: View recent activity history

### 📊 Charts & Visualizations
- Attendance trend graph (Line chart)
- Marks trend line chart
- Topic performance bar chart
- Overall performance radar chart
- Leaderboard bar chart

### 🔔 Notifications
- Browser notifications for:
  - Upcoming tests
  - Low attendance warnings
  - New PDF uploads
  - New quiz announcements

## Technology Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **React Router** - Navigation
- **Chart.js** - Data visualization
- **localStorage** - Data persistence (no backend required)

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Default Data

The application comes with 5 sample students:
- S001 - John Doe
- S002 - Jane Smith
- S003 - Bob Johnson
- S004 - Alice Williams
- S005 - Charlie Brown

All default passwords: `123456`

## Project Structure

```
src/
├── components/
│   ├── charts/          # Chart components
│   ├── Captcha.jsx      # Captcha component
│   └── PasswordInput.jsx # Password input with toggle
├── pages/
│   ├── AdminLogin.jsx
│   ├── AdminDashboard.jsx
│   ├── StudentSignup.jsx
│   ├── StudentLogin.jsx
│   ├── ForgotPassword.jsx
│   ├── StudentDashboard.jsx
│   ├── QuizTest.jsx
│   └── MockTest.jsx
├── utils/
│   ├── storage.js       # localStorage utilities
│   └── captcha.js       # Captcha generation
├── App.jsx              # Main app with routing
├── main.jsx            # Entry point
└── index.css           # Global styles
```

## Routes

- `/` - Redirects to student login
- `/admin/login` - Admin login page
- `/admin/dashboard` - Admin dashboard
- `/student/signup` - Student signup
- `/student/login` - Student login
- `/student/forgot-password` - Password recovery
- `/student/dashboard` - Student dashboard
- `/test/:quizId` - Quiz test page
- `/mock-test` - Mock practice test

## Data Storage

All data is stored in browser localStorage with the following keys:
- `students` - Student accounts
- `attendance` - Attendance records
- `marks` - Exam marks
- `quizzes` - Created quizzes
- `timetable` - Exam schedule
- `activities` - Activity logs
- `doubts` - Student doubts
- `pdfs` - Uploaded PDFs
- `topicCompletion` - Topic progress
- `activeUser` - Current logged-in user

## Features in Detail

### Password Requirements
- Minimum 6 characters
- At least one number
- Real-time validation feedback

### Captcha
- 6-character alphanumeric
- Case-insensitive matching
- Refresh button

### Quiz System
- Multiple choice questions
- Immediate score feedback
- Answer review after submission

### Mock Tests
- 10-minute timer
- 5 random questions
- Auto-submit on timeout

### Topic Tracker
- Progress bar visualization
- Unlock tests every 4 topics
- Completion tracking

## Browser Support

- Chrome (recommended)
- Firefox
- Edge
- Safari

## Notes

- This is a **frontend-only** application
- All data persists in browser localStorage
- Data is cleared when browser cache is cleared
- PDFs are stored as base64 data URLs
- Notifications require browser permission

## License

MIT






