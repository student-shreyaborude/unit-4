# Student Academic Management System

A Python-based Object-Oriented Programming project for managing student records, marks, grades, and attendance.

## Features

- Add, search, update, and delete student records
- Manage subjects and marks
- Calculate averages and grades
- Record and view attendance
- Save data using CSV files
- Handle invalid input and missing records

## OOP Concepts

- **Classes and objects:** Student, Subject, Attendance, Examination, AcademicSystem
- **Encapsulation:** Private student attributes
- **Inheritance:** Person → Student → HonorsStudent
- **Polymorphism:** Overridden academic-status method
- **Abstraction:** Reportable abstract class

## Project Structure

```text
student-academic-management-system/
├── main.py
├── README.md
└── data/
    ├── students.csv
    ├── marks.csv
    └── attendance.csv
```

CSV files are created automatically when the program runs.

## Requirements

- Python 3.8 or later
- No external packages required

## Run the Program

```bash
python main.py
```

## Menu Options

| Option | Operation |
|---|---|
| 1 | Add student |
| 2 | Search student |
| 3 | Update student |
| 4 | Delete student |
| 5 | Enter or update marks |
| 6 | Display academic report |
| 7 | Record attendance |
| 8 | Display attendance report |
| 9 | List all students |
| 0 | Save and exit |

## Grade Criteria

| Average Marks | Grade |
|---:|---|
| 90–100 | A+ |
| 80–89 | A |
| 70–79 | B |
| 60–69 | C |
| 50–59 | D |
| 40–49 | E |
| Below 40 | F |

## Data Storage

The system stores information in three CSV files:

- `students.csv` – Student details
- `marks.csv` – Subject-wise marks
- `attendance.csv` – Attendance records

## Testing

Test student registration, searching, updating, deleting, marks entry, grade calculation, attendance recording, invalid inputs, and data saving.
