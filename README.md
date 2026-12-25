# NACEST E-Learning System

An e-learning platform for students, lecturers and administrators.

## Features

- Students view learning content and syllabuses, take exams and check scores
- Lecturers upload content, syllabuses, exams and events
- Admins manage departments, lecturers, students, results, payment references and applications

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Elearning_Nacest.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `student/extract_here.zip`.
4. Create a MySQL database named `elearning_bsu` and import `sql/elearning_bsu.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/Elearning_Nacest/`.

## Database tables

`admin`, `application`, `department`, `exam`, `exam_answer`, `feedback`, `learning_content`, `lecturer`, `reference`, `result`, `session_log`, `student`, `suggestion`, `syllabus`, `upcoming_event_department`, `upcoming_event_general`, `user_login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `inc/` | Shared includes |
| `lecturer/` | Lecturer pages |
| `sql/` | Database file |
| `student/` | Student pages |
