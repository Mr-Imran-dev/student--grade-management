# Student Grade Manager

## Project Overview
Student Grade Manager is a console-based C++ application developed as part of the Software Construction & Development course. It manages student records, validates marks, prevents duplicate roll numbers, searches for students, calculates grades, and computes the class average.

## Features
- Add students with roll number, name, and marks.
- Validate marks between 0 and 100.
- Prevent duplicate roll numbers.
- Search students using roll numbers.
- Display student grades.
- Calculate the class average.
- Handle errors using exception handling.

## Technologies Used
- C++
- Object-Oriented Programming (OOP)
- STL Map
- Exception Handling
- Git and GitHub

## Grading Criteria

| Marks | Grade |
|---|---|
| 80–100 | A |
| 70–79 | B |
| 60–69 | C |
| 50–59 | D |
| 0–49 | F |

## Project Structure

```text
Student-Grade-Manager/
│
├── main.cpp
└── README.md
```

## How to Run

### 1. Compile the program

Using g++:

```bash
g++ main.cpp -o student_manager
```

### 2. Run the program

On Windows:

```bash
student_manager.exe
```

On Linux:

```bash
./student_manager
```

## Program Menu

```text
1. Add
2. Search
3. Average
4. Exit
```

## New Feature

Added a dedicated development branch for student search improvements.

## Example

```text
1.Add 2.Search 3.Average 4.Exit:
1
Roll: 101
Name: Ali
Marks: 85

Student added
```

## Learning Outcomes
- Applying OOP concepts in C++.
- Working with classes and objects.
- Using STL containers.
- Implementing input validation.
- Handling exceptions.
- Developing and managing a software project using Git and GitHub.

## Author
**Imran Khan**

BS Software Engineering

City University of Science & Information Technology (CUSIT)