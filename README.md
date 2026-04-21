# ApexPlanetTask3
#  PHP Blog Application with Authentication and CRUD

This is a simple blog web application built using **PHP** and **MySQL**. It allows users to **register**, **log in**, and **create**, **read**, **update**, and **delete** blog posts.
The project also includes search and pagination features.

---

##  Features

 User Registration & Login  
 Secure Password Hashing (using `password_hash` and `password_verify`)  
 Create, View, Edit, Delete Posts  
 Search Posts by Title or Content  
 Pagination (5 posts per page)  
 Session-based Access Control  

---

##  Project Structure

project-folder/
│
├── db.php # Database connection
├── index.php # Blog homepage with posts, search, pagination
├── create.php # Create new post (authenticated)
├── edit.php # Edit post (authenticated)
├── delete.php # Delete post (authenticated)
├── login.php # User login page
├── register.php # User registration page
├── logout.php # Logout and destroy session
└── README.md 



##  Setup Instructions

### 1. Clone or Download
       create files
### 2. Create Database
Use phpMyAdmin or MySQL CLI to create the database and tables.

Step 1: Create Database

CREATE DATABASE blog;
Step 2: Create Tables

USE blog;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);

CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  content TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
### 3. Configure Database Connection
<?php
$host = "localhost";
$db = "blog";
$user = "root";
$pass = "";

$conn = new mysqli($host, $user, $pass, $db);
if ($conn->connect_error) {
    die("Database connection failed: " . $conn->connect_error);
}
?>
### 4. Run the Application
Make sure your local server (like XAMPP ) is running and place the project folder inside the htdocs/ directory.

Then visit:http://localhost/project-folder/index.php
