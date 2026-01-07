# Student-Registration-System-Tkinter-MySQL
A Python desktop application built using Tkinter and MySQL that performs full CRUD operations (Create, Read, Update, Delete) for managing student registrations.

# 🎓 Student Registration System (Tkinter + MySQL)

A Python desktop application built using **Tkinter** and **MySQL** that performs full **CRUD (Create, Read, Update, Delete)** operations for managing student registration records. The application provides a clean graphical user interface with real-time database interaction.

---

## 📌 Features

- ➕ Add new student records  
- ✏️ Update existing student details  
- 🗑️ Delete student records  
- 📋 View all students in a tabular Treeview  
- 🔄 Real-time synchronization with MySQL database  
- ✅ Input validation and error handling  
- 🖥️ User-friendly desktop GUI  

---

## 🛠️ Tech Stack

- **Programming Language:** Python  
- **GUI Framework:** Tkinter  
- **Database:** MySQL  
- **Database Connector:** mysql-connector-python  

---

## 🗂️ Database Structure

Create the database and table in MySQL before running the application:

sql
CREATE DATABASE product_db;

USE product_db;

CREATE TABLE registration (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    course VARCHAR(100),
    fee VARCHAR(20)
);

## 🚀 How to Run the Project
- **1️⃣ Clone the Repository
git clone https://github.com/your-username/Student-Registration-System-Tkinter-MySQL.git
cd Student-Registration-System-Tkinter-MySQL

- **2️⃣ Install Required Packages
pip install mysql-connector-python

- **3️⃣ Configure Database Connection

Update the database credentials in the code if required:

def get_db_connection():
    return mysql.connector.connect(
        host='localhost',
        user='root',
        password='12345',
        database='product_db'
    )

- **4️⃣ Run the Application
python app.py


## 🖼️ Application Interface

- **Entry fields for Student ID, Name, Course, and Fee

- **Buttons for Add, Update, and Delete operations

- **Treeview table displaying all student records
