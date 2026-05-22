# Task Management Application

A full-stack Task Management Web Application that allows users to create, update, delete, and track daily tasks efficiently. The application includes secure authentication, task CRUD operations, responsive UI design, and optional real-time task updates using WebSockets.

## Features

* User Authentication & Authorization

  * User Signup and Login
  * Secure password hashing
  * JWT-based authentication
  * Protected routes

* Task Management

  * Create new tasks
  * Update existing tasks
  * Delete tasks
  * Mark tasks as completed
  * View all tasks

* Real-Time Updates (Optional)

  * Live task updates using WebSockets / Socket.IO

* Responsive Design

  * Mobile-friendly interface
  * Responsive layouts for desktop and tablets

## Tech Stack

### Frontend

* React.js
* HTML5
* CSS3
* JavaScript
* Axios

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Authentication

* JWT (JSON Web Token)
* bcrypt.js

### Optional

* Socket.IO for real-time communication

---

# Project Structure

```bash
task-management-app/
│
├── client/                 # Frontend React Application
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/                 # Backend Node.js Application
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── README.md
└── package.json
```

---

# Installation

## Clone the Repository

```bash
git clone https://github.com/your-username/task-management-app.git
cd task-management-app
```

---

# Backend Setup

## Navigate to Server Folder

```bash
cd server
```

## Install Dependencies

```bash
npm install
```

## Create `.env` File

```env
PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
```

## Start Backend Server

```bash
npm start
```

Server runs on:

```bash
http://localhost:5000
```

---

# Frontend Setup

## Navigate to Client Folder

```bash
cd client
```

## Install Dependencies

```bash
npm install
```

## Start Frontend

```bash
npm start
```

Frontend runs on:

```bash
http://localhost:3000
```

---

# API Endpoints

## Authentication Routes

| Method | Endpoint             | Description   |
| ------ | -------------------- | ------------- |
| POST   | `/api/auth/register` | Register User |
| POST   | `/api/auth/login`    | Login User    |

---

## Task Routes

| Method | Endpoint         | Description   |
| ------ | ---------------- | ------------- |
| GET    | `/api/tasks`     | Get All Tasks |
| POST   | `/api/tasks`     | Create Task   |
| PUT    | `/api/tasks/:id` | Update Task   |
| DELETE | `/api/tasks/:id` | Delete Task   |

---

# Screenshots

Add your project screenshots here.

Example:

```md
![Home Page](screenshots/home.png)
![Dashboard](screenshots/dashboard.png)
```

---

# Future Enhancements

* Task priority levels
* Due date reminders
* Drag and drop task board
* Dark mode support
* Team collaboration
* Email notifications

---

# Learning Outcomes

By building this project, you will learn:

* Full-stack web development
* REST API creation and integration
* Authentication and authorization
* MongoDB database handling
* State management in React
* Dynamic UI rendering
* Real-time communication using WebSockets
* Responsive web design

---

# Author

Developed by Rekha Kamthar

---

# License

This project is licensed under the MIT License.
