# EduPulse – Student Management System

EduPulse is a full-stack Student Management System designed to streamline academic tracking, task management, and performance analysis with a strong focus on privacy and role-based access.

---

## Features

### Student Features

* View academic performance through charts and analytics
* Track attendance
* View teacher-assigned tasks with deadlines

#### Private Task System

* Add personal tasks
* Edit or delete tasks
* Mark tasks as completed
* Personal tasks are completely private and not visible to teachers

---

### Teacher Features

* View student list
* Monitor student performance
* Assign tasks with deadlines

#### Restrictions

* Cannot view student personal tasks
* Cannot modify student personal data

---

## Key Concepts

* Role-Based Access Control (RBAC)
* Data Privacy Enforcement
* REST API Architecture
* Data Visualization

---

## Tech Stack

### Frontend

* React with TypeScript (Vite)
* Tailwind CSS
* Framer Motion
* D3.js

### Backend

* Node.js
* Express.js
* MongoDB (Mongoose)

---

## Project Structure

```
project-root/

├── client/ (Frontend)
│   ├── src/
│   ├── public/
│   └── package.json

├── server/ (Backend)
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── config/
│   └── server.js

└── README.md
```

---

## Authentication

* JWT-based authentication
* Role-based login system:

  * Student
  * Teacher

---

## API Overview

### Authentication

* POST /api/auth/register
* POST /api/auth/login

### Students

* GET /api/students
* GET /api/students/:id

### Tasks

* POST /api/tasks
* GET /api/tasks

### Personal Tasks

* POST /api/personal-tasks
* GET /api/personal-tasks
* PUT /api/personal-tasks/:id
* DELETE /api/personal-tasks/:id

---

## Database Models

* User (role-based)
* StudentProfile
* Task (teacher-assigned)
* PersonalTask (private)

---

## Setup and Installation

### Clone the repository

```
git clone https://github.com/NelliRishitha/edupulse-student-task-manager.git.git
cd edupulse-student-task-manager
```

---

### Install dependencies

Frontend:

```
npm install
```

Backend:

```
cd server
npm install
```

---

### Environment Variables

Create a `.env` file in the server folder:

```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

---

### Run the application

Start backend:

```
cd server
node server.js
```

Start frontend:

```
npm run dev
```

---

### Application URLs

Frontend: http://localhost:8080
Backend: http://localhost:5000

---

## Privacy Model

| Feature             | Student | Teacher |
| ------------------- | ------- | ------- |
| View personal tasks | Yes     | No      |
| Assign tasks        | No      | Yes     |
| View academic data  | Yes     | Yes     |
| Edit personal data  | Yes     | No      |

---

## Future Enhancements

* Real-time notifications
* File uploads for assignments
* Mobile responsiveness improvements
* AI-based performance insights

---

## License

This project is intended for educational purposes.

---

## Author

Nelli Rishitha

