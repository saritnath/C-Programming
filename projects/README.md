Student Management System in C

A console-based student record management application developed using C programming. The project demonstrates structured programming, data organization, and basic record management operations.

Overview

The Student Management System allows users to manage student records through a simple menu-driven interface.

Features

- Add Student: Enter student ID, name, and marks.
- Display Records: View all available student records.
- Search Student: Find a student using their unique ID.
- Input Validation: Handles the maximum student-record limit.

Technical Concepts

Concept| Implementation
Structures| Organizing student information
Arrays| Storing multiple student records
Functions| Modular program organization
Loops| Repeated menu operations
Conditional Statements| Menu selection and searching

Technology Stack

- Language: C
- Standard Library: "stdio.h", "string.h"
- Compiler: GCC

How to Run

Compile the program:

gcc student_management_system.c -o student_management_system

Run on Windows:

student_management_system.exe

Run on Linux/macOS:

./student_management_system

Current Limitations

- Records are stored in memory only.
- Data is not retained after the program exits.
- The application supports up to 100 student records.

Future Improvements

- Permanent file-based storage.
- Update and delete student records.
- Duplicate ID validation.
- Grade calculation and sorting.

---

Project: Student Management System
Language: C
Category: Console-Based Application
