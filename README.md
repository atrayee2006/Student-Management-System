![HTML](https://img.shields.io/badge/HTML-63.52%25-E34F26?style=for-the-badge&logo=html5)
![Python](https://img.shields.io/badge/Python-36.48%25-3776AB?style=for-the-badge&logo=python)
# 🎓 Student Management System

A web-based Student Management System developed using Python Flask and MySQL. This application helps users manage student records through a simple and user-friendly web interface.

## 📌 Project Overview

The Student Management System is designed to make student record management easier and more organized.

Users can add new student information, view existing student records, and delete student records. The application uses Flask for backend operations and MySQL for storing student information.

## ✨ Features

- **Add Student:** Add new student details, including name, age, and grade.
- **View Students:** Display all student records in a structured format.
- **Delete Student:** Remove student records from the database.
- **MySQL Integration:** Store and manage student information using MySQL.
- **User-Friendly Interface:** Simple and easy-to-use web interface.
- **Flask Backend:** Handle application logic and database operations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage Structure |
| CSS3 | Webpage Styling |
| Bootstrap | Responsive User Interface |
| Python | Backend Programming |
| Flask | Web Framework |
| MySQL | Database Management |

## 📂 Project Structure

```text
Student Manager/
│
├── templates/
│   └── index.html
│
├── database/
│   └── student_management.sql
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 🗄️ Database Structure

Database Name: `StudentDB`

Table Name: `students`

| Column | Description |
|---|---|
| id | Unique Student ID |
| name | Student Name |
| age | Student Age |
| grade | Student Grade |

## ⚙️ Requirements

Before running this project, make sure you have installed:

- Python 3.x
- MySQL Server
- MySQL Workbench (optional)
- Visual Studio Code (recommended)

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/atrayee2006/Student-Management-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd "Student Manager"
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure MySQL Database

Open MySQL Workbench and create a database named:

```sql
CREATE DATABASE StudentDB;
```

Create the students table:

```sql
USE StudentDB;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    grade VARCHAR(20) NOT NULL
);
```

### Step 7: Configure Environment Variables

Create a `.env` file in the root directory.

Add your MySQL configuration:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=StudentDB
```

Replace `your_mysql_password` with your own MySQL password.

**Important:** Never upload your actual `.env` file or database password to GitHub.

### Step 8: Run the Application

Execute:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## 📖 How to Use

1. Open the application in your browser.
2. Enter student name, age, and grade.
3. Submit the form to add a student.
4. View the student records on the homepage.
5. Use the Delete option to remove a student record.

## 🔮 Future Improvements

The following features can be added in future versions:

- Update Student Information
- Search Student Records
- Student Login and Authentication
- Admin Dashboard
- Improved User Interface

## 🔐 Security

- Database credentials are stored in environment variables.
- The `.env` file is excluded from Git tracking.
- The `.env.example` file provides a sample configuration.

## 👩‍💻 Author

Atrayee Chowdhury

## 📌 Project Status

Basic Student Management System – Completed.
