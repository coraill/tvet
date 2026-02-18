STUDENT COURSE REGISTRATION SYSTEM
The project overview

This project is a RESTful backend API that I built to manage student registrations and course enrollments.

The system allows students to:
Register into the system
View available courses
Enroll in courses

I used Node.js and Express to build the backend server, and MySQL as the database. 
I tested all endpoints using Postman to make sure everything works correctly.
This project supports full CRUD operations for students, courses, and enrollments.

Technologies I used

Node.js for runtime environment
Express.js for backend framework
MySQL2 for database driver
Postman for API testing
VS Code For text editing

MY PROJECT STRUCTURE

studentcoursers/
│
├── server.js       → This server file contains all routes (API routes)
├── dbconnect.js    → To connect to the database
└── package.json    → All my project's dependencies

DATABASE (steps)

First, create a MySQL database called:

studentcoursers


Then run the following SQL queries:

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE courses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE enrollments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT,
    course_id INT,
    enrollment_date DATE
);

Installation & Setup

Clone the repository:
git clone https://github.com/coraill/tvet.git

Install dependencies:
npm install

Start the server:
npm start


The server runs on:
http://localhost:3000

🔗 API Endpoints
 Students
Method	Endpoint	Description
POST	/students	Register a student
GET	/students	Get all students
➤ POST /students

Request Body:

{
  "name": "Papa Corail",
  "email": "papacorail@egmail.com"
}


Response:

{
  "message": "Student registered successfully"
}

📚 Courses
Method	Endpoint	Description
POST	/courses	Add a new course
GET	/courses	Get all courses
➤ POST /courses

Request Body:

{
  "course_name": "Javascript"
}


Response:

{
  "message": "Course added successfully"
}

NEXT: Enrollments
Method	Endpoint	Description
POST	/enrollments	Enroll a student in a course
GET	/enrollments	Get all enrollments with course details
➤ POST /enrollments

Request Body:

{
  "student_id": 1,
  "course_id": 1
}


Response:

{
  "message": "Student enrolled successfully"
}

NEXT: Functional Requirements

~Students can register into the system
~Administrators can add and manage courses
~Students can enroll in available courses
~View all registered students
~View all available courses
~View student enrollments

NEXT: Non-Functional Requirements

Security: Student and course data is securely stored in the database
Performance: The system responds quickly to API requests
Scalability: The system can support many students and courses
Reliability: The system ensures data consistency and proper database handling

Done by
        IYIZIRE Corail
        L4SWD A
