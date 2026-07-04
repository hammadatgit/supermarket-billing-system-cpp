# Supermarket Billing System (C++)

## Overview

The Supermarket Billing System is a console-based application developed in C++ to automate basic supermarket operations such as product management, billing, and receipt generation. The system allows administrators to manage inventory records and enables customers to purchase products while automatically generating bills.

This project was developed as an academic learning project to strengthen concepts of Object-Oriented Programming (OOP), file handling, and menu-driven application development in C++.

---

## Features

### Administrator Module

* Add new products
* Modify existing product details
* Delete products from inventory
* Maintain product records using file storage

### Buyer Module

* View available products
* Purchase products
* Generate itemized receipts
* Calculate total bill automatically

---

## Technologies Used

* C++
* Object-Oriented Programming (OOP)
* File Handling (fstream)
* Standard Library

---

## Project Structure

```text
├── Billing System.cpp
├── database.txt
└── README.md
```

### File Description

| File               | Purpose                                   |
| ------------------ | ----------------------------------------- |
| Billing System.cpp | Main source code of the application       |
| database.txt       | Stores product records and inventory data |
| README.md          | Project documentation                     |

---

## How to Run

### Using g++

Compile the program:

```bash
g++ "Billing System.cpp" -o billing_system
```

Run the executable:

```bash
./billing_system
```

### Using Visual Studio

1. Create a new C++ Console Application.
2. Replace the generated source file with `Billing System.cpp`.
3. Place `database.txt` in the project directory.
4. Build and run the project.

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Object-Oriented Programming concepts
* File handling using fstream
* Menu-driven application development
* Data persistence using text files
* Basic inventory and billing system design

---

## Future Improvements

* Graphical User Interface (GUI)
* Database integration (MySQL/SQL Server)
* User authentication system
* Inventory stock tracking
* Sales reporting and analytics
* Product search functionality

---

## Author

**Hammad Hassan**

BS Computer Science

Aspiring Software Engineer | AI & .NET Enthusiast
