# Bank-Management-System-using-OOP-Concepts-Python

````md
# 🏦 Bank Management System

A simple yet practical **Bank Management System** built using **Python**, **Object-Oriented Programming (OOP)**, and **JSON-based data storage**.

This project simulates real-world banking operations such as account creation, deposits, withdrawals, account updates, and account deletion while storing data permanently in a JSON file.

---

## 📌 Project Overview

The Bank Management System is a console-based application that allows users to perform common banking operations through a menu-driven interface.

The project was developed to strengthen understanding of:

- Object-Oriented Programming (OOP)
- File Handling
- JSON Data Storage
- Python Classes and Methods
- Exception Handling
- CRUD Operations (Create, Read, Update, Delete)

All account information is stored in a local JSON file, making the data persistent even after the application is closed.

---

## 🎯 Objectives

The primary goals of this project are:

- To implement real-world banking functionalities.
- To practice Python OOP concepts.
- To understand persistent data storage using JSON.
- To build a menu-driven application.
- To learn how CRUD operations work in practical applications.

---

## ✨ Features

### 1️⃣ Create Account

Users can create a new bank account by providing:

- Name
- Age
- 4-digit PIN

The system automatically generates a unique account number.

#### Validation Rules

- User must be at least 18 years old.
- PIN must contain exactly 4 digits.

---

### 2️⃣ Deposit Money

Users can deposit money into their account after successful authentication using:

- Account Number
- PIN

The account balance is updated instantly and saved to the database.

---

### 3️⃣ Withdraw Money

Users can withdraw money from their account.

The system checks:

- Account validity
- Available balance

Withdrawal is allowed only if sufficient funds are available.

---

### 4️⃣ View Account Details

Users can securely access and view their account information using:

- Account Number
- PIN

Displayed information includes:

- Name
- Age
- Account Number
- Balance

---

### 5️⃣ Update Account Details

Users can update:

- Name
- PIN

Restricted fields:

- Account Number
- Age
- Balance

These fields cannot be modified.

---

### 6️⃣ Delete Account

Users can permanently remove their account from the database after confirmation.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core Programming Language |
| JSON | Data Storage |
| OOP | Application Structure |
| pathlib | File Management |
| random | Account Number Generation |
| string | Random Character Generation |

---

## 📂 Project Structure

```text
Bank-Management-System/
│
├── main.py
├── data.json
├── README.md
│
└── assets/
````

### File Description

#### main.py

Contains:

* Bank Class
* Banking Logic
* CRUD Operations
* Menu-Driven Interface

#### data.json

Stores all account records.

Example:

```json
[
  {
    "name": "John",
    "age": 25,
    "pin": "1234",
    "account_no": "A1B234C",
    "balance": 5000
  }
]
```

---

## 🧠 Concepts Implemented

### Object-Oriented Programming

The entire system is built around a Bank class.

Implemented concepts:

* Classes
* Objects
* Methods
* Class Variables
* Class Methods

### File Handling

The application reads and writes data using Python's file handling capabilities.

This ensures:

* Data Persistence
* Easy Data Retrieval
* Permanent Storage

### JSON Data Storage

Instead of using a traditional database, account information is stored in a JSON file.

Benefits:

* Lightweight
* Human-readable
* Beginner-friendly
* Easy to maintain

---

## CRUD Operations

| Operation | Feature                |
| --------- | ---------------------- |
| Create    | Create Account         |
| Read      | Show Account Details   |
| Update    | Update Account Details |
| Delete    | Delete Account         |

---

## 🔄 Application Workflow

```text
Start Program
      │
      ▼
Load Existing Data
      │
      ▼
Display Menu
      │
      ▼
User Selects Operation
      │
      ▼
Validate Inputs
      │
      ▼
Perform Banking Operation
      │
      ▼
Update JSON Database
      │
      ▼
Display Result
      │
      ▼
Return To Menu
```

---

## 🚀 How To Run

### Clone Repository

```bash
git clone https://github.com/yourusername/bank-management-system.git
```

### Navigate To Project Directory

```bash
cd bank-management-system
```

### Run Application

```bash
python main.py
```

---

## 📸 Sample Menu

```text
========================================
        BANK MANAGEMENT SYSTEM
========================================

1. Create Account
2. Deposit Money
3. Withdraw Money
4. Show Details
5. Update Details
6. Delete Account
7. Exit
```

---

## 🔐 Security Features

Current security measures include:

* PIN-based authentication
* Input validation
* Age validation
* Account existence verification

---

## 🔮 Future Enhancements

* GUI using Tkinter
* MySQL Database Integration
* Transaction History
* Money Transfer Between Accounts
* Account Statements
* Interest Calculation
* Admin Dashboard
* Flask/Django Web Application
* Password Hashing
* OTP Verification

---

## 📚 Learning Outcomes

Through this project, the following concepts were learned and applied:

* Python Programming
* Object-Oriented Programming
* File Handling
* JSON Manipulation
* Data Validation
* Exception Handling
* CRUD Operations
* Software Development Fundamentals

---

## 💡 Project Purpose

This project was created to simulate the core functionalities of a banking system while applying Python programming concepts in a practical way.

The main purpose of this project is to:

* Understand how real-world applications manage user data.
* Learn Object-Oriented Programming through hands-on implementation.
* Practice file handling and data persistence using JSON.
* Build confidence in developing complete Python applications.

---
