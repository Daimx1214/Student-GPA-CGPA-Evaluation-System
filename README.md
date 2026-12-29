# Student GPA & CGPA Evaluation System (C++)

A console-based academic evaluation system written in C++, built as a university Object-Oriented Programming project. It takes subject marks semester by semester, calculates each semester's GPA using credit-hour weighting, and produces a final CGPA for the full 8-semester degree.

## Overview

The repository contains two versions of the program, both built on the same class design (`DegreeResult` for student/semester data and `Calculator` for the grading logic):

| File | Description |
|---|---|
| `GPA and CGPA.cpp` | Semester-by-semester input loop that computes GPA per semester and the final CGPA after 8 semesters. |
| `DegreeResult.cpp` | Alternate version that walks through each semester's details and prints the final CGPA. |

## Features

- Enter subject marks and credit hours for all 8 semesters of a degree
- Credit-hour weighted GPA calculation for each semester
- Final CGPA aggregation across the whole degree
- Separation of concerns: student data (`DegreeResult`) vs. calculation logic (`Calculator`)
- Sequential console flow with a consolidated result summary at the end

## Tech Stack

- **Language:** C++
- **Concepts:** Classes and objects, encapsulation, arrays, function-based modular design, console I/O
- **Compiler:** g++ (or any standard C++ compiler)

## How to Compile & Run

```bash
git clone https://github.com/Daimx1214/Student-GPA-CGPA-Evaluation-System.git
cd Student-GPA-CGPA-Evaluation-System

g++ "GPA and CGPA.cpp" -o gpa-evaluator
./gpa-evaluator
```

The alternate version compiles the same way:

```bash
g++ DegreeResult.cpp -o degree-result
./degree-result
```

On Windows, run `gpa-evaluator.exe` instead of `./gpa-evaluator`.

## How It Works

1. Enter the student's details.
2. For each semester, enter subject marks and credit hours.
3. The program calculates and displays that semester's GPA.
4. After the 8th semester, it prints the final CGPA for the degree.

## Learning Outcomes

- Translating a real university grading system into code
- Designing a multi-step program with clear class responsibilities
- Storing and reusing per-semester results for cumulative calculation

## Possible Extensions

- Configurable number of semesters and subjects
- Saving results to a file for record keeping
- GPA target prediction ("what GPA do I need next semester?")

## Author

**Daim Ali** — BS Computer Science student at MNS University of Agriculture, Multan, focused on .NET development, problem solving and software engineering.

- Portfolio: https://daim-portfolio-wine.vercel.app
- LinkedIn: https://www.linkedin.com/in/daimx1214
- Fiverr: https://www.fiverr.com/daimx1214
- Email: daimx1214@gmail.com
