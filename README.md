# Student Performance Management System

A console-based C++ application (CS118 coursework project) for managing student academic records — supports adding, updating, deleting, and analyzing student performance with file persistence.

## Features
- Add, update, and delete student records (roll number, name, section, marks)
- Automatic calculation of total marks, percentage, and letter grade (A–F)
- Marks tracked across 3 quizzes, 2 assignments, midterm, and final exam
- Search student by roll number
- Class statistics: average, highest, lowest percentage, and topper(s)
- Sort students by percentage (descending)
- Subject-wise average statistics per component
- Export a formatted report to a text file
- Data persistence using file handling (loads/saves from `students.txt`)
- Input validation for all numeric and text fields

## Technologies
- C++ (arrays, structs, functions, file handling — no STL containers)

## How to Run
1. Clone the repository
2. Compile: `g++ SPMS.cpp -o output`
3. Run: `./output`
