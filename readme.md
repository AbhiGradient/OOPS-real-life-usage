# OOPs - Real Life Usage

This repository contains the C++ programs completed as part of the **Unit I – VI C++ Programming / OOPs activities**.

The programs demonstrate the use of Object-Oriented Programming concepts such as classes, objects, inheritance, abstraction, polymorphism, virtual functions, operator overloading, file handling, exception handling, templates, and the Standard Template Library (STL) through simple real-life examples.

## Student Details

| Details              | Information                          |
| -------------------- | ------------------------------------ |
| **Student Name**     | Abhishek Sapkale                     |
| **Roll no.**         | AD2152                               |
| **PRN**              | 125UAD1349                           |
| **Class / Division** | SY B.Tech AI & DS – Div A            |
| **Course Name**      | Object Oriented Programming with C++ |
| **Units**            | Unit I, II, III, IV, V, VI           |

---

## Unit I – Programs

### 1. Smart Farm Sensor Monitor

A farm monitoring program that stores soil moisture readings from multiple field sensors. Each sensor keeps its ID, moisture level, and recording time, and its reading can be updated when new data arrives.

**Concepts used:**

- Classes and Objects
- Encapsulation (private data members)
- Constructors
- Constant member functions
- STL Vector

### 2. Student Attendance Tracker

An attendance program that records whether a student was present in each class and calculates the attendance percentage from total and attended classes.

**Concepts used:**

- Classes and Objects
- Encapsulation
- Constructors
- Constant member functions
- Derived value calculation (attendance percentage)

### 3. Product Inventory Manager

An inventory program that stores product details such as ID, name, price, and stock, and keeps a live count of the total number of products.

**Concepts used:**

- Classes and Objects
- Constructors and Destructors
- Getter functions
- Static data members
- Static member functions
- Constant member functions

### MINI_PROJECT : Smart Home Manager

A menu-driven smart home manager that controls devices such as Smart Light, Thermostat, Security Camera, and Door Lock. The user can view a home dashboard, switch devices ON or OFF, and change a device's status using its device ID.

**Concepts used:**

- Inheritance
- Protected members
- Virtual functions
- Function overriding
- Runtime polymorphism
- Virtual destructor
- Dynamic memory allocation
- Menu-driven programming

---

## Unit II – Programs

### 1. Employee Payroll System

A payroll program with an abstract Employee base class and three employee types: Full-Time, Part-Time, and Intern. Each type calculates pay differently: fixed monthly salary, hourly rate multiplied by hours worked, or a monthly stipend.

**Concepts used:**

- Classes and Objects
- Inheritance
- Encapsulation
- Constructors with initializer lists
- Abstract classes
- Pure virtual functions
- Function overriding
- Salary calculation

### 2. Payment Gateway System

A payment system demonstrating an abstract base class and different payment methods such as Credit Card, UPI, and Net Banking, all managed through a vector of smart pointers.

**Concepts used:**

- Abstraction
- Abstract classes
- Pure virtual functions
- Inheritance
- Function overriding
- Runtime polymorphism
- Virtual destructor
- Smart pointers
- STL Vector

### 3. Vehicle Fleet Management

A fleet management program containing vehicles such as Truck, Delivery Van, and Delivery Bike. Each vehicle displays its own details through overridden functions, and the fleet is stored as a vector of smart pointers.

**Concepts used:**

- Inheritance
- Protected members
- Function overriding
- Virtual functions
- Runtime polymorphism
- Virtual destructor
- Smart pointers
- STL Vector

### MINI_PROJECT : Banking System

A menu-driven banking system with Savings, Current, and Fixed Deposit accounts. The user enters account details, selects an account type, and performs deposit, withdrawal, account information display, and interest calculation. Interest is 4% for savings, none for current, and 7% per year for fixed deposit.

**Concepts used:**

- Inheritance
- Abstraction
- Abstract classes
- Pure virtual functions
- Virtual functions
- Runtime polymorphism
- Virtual destructor
- Dynamic memory allocation
- Menu-driven programming

---

## Unit III – Programs

### 1. Shape Area System

A shape area calculator with an abstract Shape base class and derived shapes: Circle, Rectangle, and Triangle. Each shape reports its own details and calculates its area through runtime polymorphism.

**Concepts used:**

- Abstraction
- Abstract classes
- Pure virtual functions
- Inheritance
- Function overriding
- Runtime polymorphism
- Virtual destructor
- Smart pointers
- STL Vector

### 2. Complex Number Operations

A complex number program that overloads operators so complex numbers can be added, subtracted, multiplied, and compared using natural syntax such as `num1 + num2`.

**Concepts used:**

- Operator overloading (`+`, `-`, `*`, `==`)
- Constructors with default arguments
- Constant member functions
- Returning objects by value

### 3. Data Checker

A validation utility class that checks real-life input rules: marks between 0 and 100, transaction amounts within a valid range, and names containing only letters and spaces.

**Concepts used:**

- Classes and Objects
- Input validation
- String handling
- Character functions (`isalpha`)
- Range-based for loop
- Constant member functions

### MINI_PROJECT : Media Player

A media player simulation with Audio, Video, and Image types built on a common Media base class. Each type responds to play, pause, stop, and show-details operations in its own way.

**Concepts used:**

- Inheritance
- Protected members
- Virtual functions
- Function overriding
- Runtime polymorphism
- Virtual destructor
- Dynamic memory allocation
- STL Vector of base class pointers

---

## Unit IV – Programs

### 1. Student Records Manager

A student records program that writes student details (ID, name, and score) to a CSV file, then reads the file back line by line and rebuilds each record by splitting the comma-separated values.

**Concepts used:**

- Classes and Objects
- Encapsulation
- Constructors and Default Constructors
- File handling (`ofstream`, `ifstream`)
- CSV reading and writing
- String streams (`stringstream`)
- Constant member functions

### 2. System Log Analyzer

A log analysis program that creates a system log file with INFO, WARNING, ERROR, and CRITICAL entries, reads it back, and filters out only the important ERROR and CRITICAL events along with their total count.

**Concepts used:**

- Structures
- File handling (`ofstream`, `ifstream`)
- Text file reading line by line
- String searching (`find`)
- STL Vector
- Range-based for loop

### 3. Image Metadata Storage

A binary file program that stores image information such as width, height, and format (PNG, JPEG, WEBP) as raw structure data in a binary file and reads it back to display every image record.

**Concepts used:**

- Structures
- Binary file handling (`ios::binary`)
- `read()` and `write()` functions
- `reinterpret_cast`
- Character arrays

### MINI_PROJECT : Library Book Management System

A menu-driven library system that stores books in a text file so that data stays saved between runs. The user can add a book, view all books, search by ISBN, issue and return books, update book details, and view an availability report.

**Concepts used:**

- Structures
- File handling (`ifstream`, `ofstream`)
- Data persistence with a delimiter-separated text file
- STL Vector
- Searching and updating records
- Duplicate checking
- Menu-driven programming

---

## Unit V – Programs

### 1. Bank Account with Custom Exception

A bank account program that handles invalid operations safely. A custom `InsufficientFundsException` is thrown when the withdrawal amount is more than the balance, and standard exceptions handle negative deposits or opening balances.

**Concepts used:**

- Exception handling (`try`, `catch`, `throw`)
- Custom exception class
- Inheritance from `std::exception`
- Overriding `what()`
- Standard exceptions (`invalid_argument`)
- Multiple catch blocks
- Classes and Objects

### 2. Generic Sorting Utility

A generic sorting program using function templates. The same `sortItems` and `displayItems` functions sort and display a list of integer IDs, decimal scores, and city names without rewriting the code for each type.

**Concepts used:**

- Function templates
- Generic programming
- Templates with STL Vector
- Sorting logic
- Range-based for loop

### 3. Generic Stack

A stack class built with a class template that works for both integers and strings, such as a stack of numbers and a stack of editor commands. It throws exceptions on stack overflow and underflow.

**Concepts used:**

- Class templates
- Dynamic memory allocation
- Destructor
- Deleted copy constructor and copy assignment
- Exception handling (`overflow_error`, `underflow_error`, `invalid_argument`)
- `explicit` constructor

### MINI_PROJECT : Dynamic Array

A generic dynamic array class template that supports insert, remove, get by index, size, and display. It uses exceptions to report an invalid capacity, a full array, and an out-of-range index.

**Concepts used:**

- Class templates
- Dynamic memory allocation
- Destructor
- Exception handling (`invalid_argument`, `overflow_error`, `out_of_range`)
- Bounds checking
- Element shifting on deletion

---

## Unit VI – Programs

### 1. Employee Data Manager

An employee data program that sorts employees by age, finds the salary of a particular employee using a map, and identifies the highest-paid employee.

**Concepts used:**

- STL Vector
- STL Map
- Lambda expressions
- `sort()` with custom comparison
- `max_element()`
- Iterators and `find()`

### 2. Web Server Request Counter

A web server log analysis program that counts how many requests each IP address made and displays the IP addresses ranked from the most active to the least active.

**Concepts used:**

- STL Map
- STL Vector of pairs
- Lambda expressions
- `sort()` with custom comparison
- Structures
- Range-based for loop

### 3. Student Marks Statistics

A marks analysis program that calculates the average, minimum, and maximum marks, sorts the marks, finds the top three scores, lists unique marks, and shows the grade distribution (A, B, C, D).

**Concepts used:**

- STL Vector
- STL Set
- STL Map
- STL Priority Queue
- STL algorithms (`accumulate`, `min_element`, `max_element`, `sort`)
- Range-based for loop

### MINI_PROJECT : Online Shopping Cart

A shopping system with a product catalog, shopping cart, category list, and featured products ranked by discount. It also supports product search, category-wise cart count, and a final invoice showing the total savings and the final amount.

**Concepts used:**

- STL Map
- STL Vector
- STL Set
- STL Priority Queue with custom comparator
- Lambda expressions
- STL algorithms (`sort`, `find_if`, `count_if`)
- Structures

---

## Concepts Covered

### Unit I

- Classes and Objects
- Encapsulation
- Constructors and Destructors
- Constant Member Functions
- Static Data Members and Static Member Functions
- Inheritance and Protected Members
- Virtual Functions and Function Overriding
- Dynamic Memory Allocation
- STL Vector

### Unit II

- Inheritance
- Abstraction
- Abstract Classes and Pure Virtual Functions
- Function Overriding
- Runtime Polymorphism
- Virtual Destructor
- Smart Pointers
- STL Vector
- Dynamic Memory Allocation

### Unit III

- Abstract Classes and Pure Virtual Functions
- Runtime Polymorphism
- Operator Overloading
- Default Arguments
- Input Validation and String Handling
- Smart Pointers
- Dynamic Memory Allocation
- Real-life application of OOP concepts

### Unit IV

- Text File Handling (`ifstream`, `ofstream`)
- CSV Reading and Writing
- String Streams
- Binary File Handling (`read()`, `write()`)
- Data Persistence
- Structures
- STL Vector

### Unit V

- Exception Handling (`try`, `catch`, `throw`)
- Custom Exception Classes
- Standard Exceptions
- Function Templates
- Class Templates
- Generic Programming
- Dynamic Memory Allocation

### Unit VI

- STL Containers (`vector`, `map`, `set`, `priority_queue`)
- STL Algorithms (`sort`, `find_if`, `count_if`, `accumulate`, `min_element`, `max_element`)
- Lambda Expressions
- Iterators
- Custom Comparators

---

## Repository Structure

```text
real_life_applications/
│
├── README.md
├── .gitignore
│
├── UNIT_1/
│   ├── Program_1/
│   ├── Program_2/
│   ├── program_3/
│   └── mini_project/
│
├── UNIT_2/
│   ├── Program_1/
│   ├── Program_2/
│   ├── Program_3/
│   └── mini_project/
│
├── UNIT_3/
│   ├── Program_1/
│   ├── Program_2/
│   ├── program_3/
│   └── mini_project/
│
├── UNIT_4/
│   ├── Program_1/
│   ├── Program_2/
│   ├── Program_3/
│   └── mini_project/
│
├── UNIT_5/
│   ├── Program_1/
│   ├── Program_2/
│   ├── Program_3/
│   └── mini_project/
│
└── UNIT_6/
    ├── Program_1/
    ├── Program_2/
    ├── Program_3/
    └── mini_project/
```

Each program folder contains its C++ source code and a screenshot of its output. Unit IV folders also contain the data files created or used by the programs (`student_data.csv`, `system.log`, `image_data.bin`, `books.txt`).

---

## How to Run

1. Clone or download this repository.
2. Open the folder of the required program.
3. Compile the `.cpp` file using a C++ compiler.
4. Run the generated executable from inside the same folder.

Example:

```bash
g++ -std=c++17 program_1.cpp -o program_1
./program_1
```

> **Note:** Unit IV programs read and write files using relative paths, so they must be run from their own program folder.

---

## Purpose

The purpose of this repository is to implement and understand **Object-Oriented Programming concepts in C++ using real-life examples** as part of the Unit I – VI C++ programming activities.