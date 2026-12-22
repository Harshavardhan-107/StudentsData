# 🎓 Student Portfolio & Management System

A full-stack web application designed for universities and
educational departments to showcase departmental information
and manage student records through a user-friendly interface.

The application allows users to add new students, store
student information, and dynamically display student records
using frontend and backend integration.

## 📌 Project Overview

The main objective of this project is to provide a centralized
platform for managing student information within a university
or educational department.

It combines a departmental portfolio website with dynamic
student data management functionality.

## ✨ Features

- University and department portfolio website
- Interactive navigation bar
- Dynamic student registration
- Add new student records
- Display student information
- Frontend and backend integration
- Dynamic data fetching
- REST API integration
- Reusable React components
- Image carousel and banner section
- About and Contact pages
- Organized component-based architecture

## 🛠️ Technologies Used

### Frontend

- React.js
- JavaScript
- HTML5
- CSS3
- React Bootstrap
- React Router

### Backend

- Node.js
- Express.js
- REST APIs
- Nodemon

### Development Tools

- Visual Studio Code
- npm
- Git
- GitHub

## 📁 Project Structure

```text
Student-Management-System/
│
├── backend/
│   ├── models/
│   │   └── Student.js
│   ├── index.js
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── workshop/
│   ├── public/
│   │   ├── images/
│   │   ├── download.png
│   │   ├── images.zip
│   │   ├── index.html
│   │   └── robots.txt
│   │
│   ├── src/
│   │   ├── dynamicData/
│   │   │   ├── addStudents.js
│   │   │   └── studentsData.js
│   │   │
│   │   ├── landingPage/
│   │   │   ├── aboutPage.js
│   │   │   ├── accountPage.js
│   │   │   ├── banner.js
│   │   │   ├── contact.js
│   │   │   ├── footer.js
│   │   │   ├── give.js
│   │   │   ├── header.js
│   │   │   ├── landing.js
│   │   │   ├── mainPage.js
│   │   │   ├── navSection.js
│   │   │   ├── portfolio.js
│   │   │   └── studentsData.js
│   │   │
│   │   ├── App.css
│   │   ├── Home.js
│   │   ├── index.js
│   │   └── setup.js
│   │
│   ├── .gitignore
│   ├── package.json
│   └── package-lock.json
│
└── README.md
```

## ⚙️ Application Modules

### 1. Landing Page

Displays departmental information, banners, navigation
links, and other portfolio-related content.

### 2. Add Student

Provides a form to enter and submit new student information,
such as student name, age, and grade.

### 3. Student Data

Retrieves student records from the backend and displays
the information dynamically on the website.

### 4. Backend Management

Handles incoming requests, student data processing,
and communication between the application layers.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /getStudent | Retrieve student records |
| POST | /addStudent | Add a new student record |

## 🚀 Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- Visual Studio Code

### Step 1: Download the Project

Clone or download the repository and open the project
folder in Visual Studio Code.

### Step 2: Start the Backend

Open a terminal and execute:

```bash
cd backend
npm install
npm start
```

### Step 3: Start the Frontend

Open another terminal and execute:

```bash
cd workshop
npm install
npm start
```

### Step 4: Open the Application

Frontend:

http://localhost:3000

Backend:

http://localhost:4000

Make sure both frontend and backend servers are running.
Configure the required database connection before using
student data management features.

## 📚 Key Learnings

Through this project, I gained practical knowledge of:

- React component-based development
- React Router and navigation
- Form handling in React
- Dynamic data rendering
- Frontend and backend communication
- REST API development
- Student data management
- Node.js and Express.js
- Full-stack application architecture

## 🔮 Future Enhancements

- Student record editing and deletion
- Student search and filtering
- Admin authentication
- Student profile image upload
- Department-wise student classification
- Student management dashboard
- Export student records
- Cloud deployment

## 👨‍💻 Author

**T. Harsha Vardhan**

B.Tech Information Technology - 2026

Aspiring Frontend Developer

---

⭐ If you find this project useful, consider giving
this repository a star.
