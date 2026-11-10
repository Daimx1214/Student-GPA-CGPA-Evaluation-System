# 📊 University GPA & CGPA Evaluator (C++)

A terminal-based academic evaluation system built in C++ that computes semester GPAs and an overall CGPA for a full degree program. The project emphasizes structured programming, data organization, and practical application of object-oriented principles.

## 🧠 Concept

This program mimics how universities calculate student performance across multiple semesters. It collects subject-level marks, applies credit-based weighting, and produces GPA values for each semester. At the end, it aggregates all results to compute a final CGPA and performance category.

The focus of this project is not just calculation, but organizing academic data logically and processing it step-by-step.

## ⚙️ Capabilities

* Accepts academic input for all semesters in a degree timeline
* Applies weighted calculations based on subject credit hours
* Maintains GPA records internally for cumulative processing
* Generates a complete academic summary at the end
* Categorizes final performance using CGPA thresholds
* Separates responsibilities using multiple classes

## 🧩 Technical Highlights

* **Language:** C++
* **Key Areas Covered:**

  * Class-based architecture
  * Data encapsulation
  * Array-based storage
  * Function overloading
  * Input/output stream handling

## 🏗️ Implementation Approach

The system is divided into logical components:

* One part handles student-related details
* Another focuses purely on numerical processing and grading logic

Each semester’s data is processed individually, stored, and then reused for final CGPA calculation. The program runs sequentially, ensuring all data is captured before producing results.

## ▶️ Running the Project

### Requirements

* Any C++ compiler

### Commands

```bash id="run2"
git clone https://github.com/your-username/gpa-evaluator.git
cd gpa-evaluator

g++ main.cpp -o evaluator
./evaluator
```

## 🖥️ User Flow

The user inputs personal details followed by subject marks for each semester. The system calculates GPA instantly for each stage and finally presents a consolidated CGPA with performance evaluation.

## 🔮 Future Scope

* Add predictive analytics for future GPA targets
* Introduce dynamic subject/credit configurations
* Implement persistent storage using files or database
* Extend into a GUI-based desktop application
* Enable multi-student record handling

## 🎯 Skills Developed

* Designing structured multi-step programs
* Managing and storing computed data efficiently
* Translating academic grading systems into code
* Building reusable and maintainable logic
* Improving clarity in program flow and design

## 👨‍💻 Author

**Daim Ali**

Computer Science Undergraduate

Focused on Backend Development, Algorithms, and Software Design


## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Daim_Ali-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/daimx1214/)
