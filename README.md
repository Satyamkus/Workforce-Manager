Workforce Manager – Employee & Payroll Management System

A Java-based Employee Management System that provides two interfaces for managing employee records: a Graphical User Interface (GUI) built using Java Swing and a Command-Line Interface (CLI) built using Core Java.

The application supports employee record management, including adding, viewing, updating, and deleting employee details. The GUI version additionally provides payroll management functionality with automatic salary calculations and MySQL database integration.

This project demonstrates practical implementation of Core Java, Object-Oriented Programming (OOP), JDBC, MySQL, File Handling, and Java Swing.

Project Overview

Workforce Manager is designed to provide a simple and efficient way to manage employee information through two different approaches.

1. GUI-Based Employee Payroll Management System

A desktop application developed using Java Swing that allows administrators to manage employee records and calculate salaries through an interactive graphical interface.

Features:

Secure Login Interface (currently uses hardcoded credentials).
Add new employee records.
View all employee records.
Delete employee records by ID.
Automatic salary calculation.
Store and retrieve employee information using MySQL.
Interactive dashboard using Java Swing.
2. CLI-Based Workforce Manager

A console-based application developed using Core Java and file handling techniques.

Features:

Add new employee records.
View employee details.
Update existing employee information.
Delete employee records.
Menu-driven console interface.
Store employee information in individual .txt files.
Perform CRUD operations using Java File I/O.
Technologies Used
Technology	Purpose
Java (Core Java)	Application development and business logic
OOP Concepts	Classes, Objects, Encapsulation
Java Swing	GUI development
JDBC	Java-MySQL connectivity
MySQL	Database management
File Handling	Employee data storage in text files
Java Collections	Data management where implemented
Eclipse / IntelliJ IDEA	Development environment
Git & GitHub	Version control and project hosting
Project Structure
text
Workforce-Manager/
│
├── GUI-Version/
│   ├── src/
│   │   └── com/payroll/
│   │       ├── DBConnection.java
│   │       ├── Employee.java
│   │       ├── LoginWindow.java
│   │       └── DashboardWindow.java
│   │
│   ├── screenshots/
│   │   ├── login_screen.png
│   │   ├── dashboard.png
│   │   ├── add_employee_output.png
│   │   └── database_output.png
│   │
│   └── README.md
│
├── CLI-Version/
│   ├── WorkforceManager.java
│   ├── EmployeeData/
│   │
│   └── README.md
│
└── README.md


Note: The structure above represents the suggested organization. Adjust folder names and paths to match the actual repository.

GUI Version – Employee Payroll Management
Salary Calculation

The GUI application calculates employee net salary using basic salary, allowances, and deductions.

Formula:

text
Net Salary = Basic Salary + HRA + DA + TA - Deductions

Component	Calculation
HRA	10% of Basic Salary
DA	8% of Basic Salary
TA	5% of Basic Salary
Deductions	2% of Basic Salary
Example

For a basic salary of ₹20,000:

HRA = ₹2,000
DA = ₹1,600
TA = ₹1,000
Deductions = ₹400
Net Salary = ₹24,200
MySQL Database Setup

Create the database using MySQL Workbench:

sql
CREATE DATABASE payroll_system;

USE payroll_system;

CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50),
    salary DOUBLE,
    hra DOUBLE,
    da DOUBLE,
    ta DOUBLE,
    deductions DOUBLE,
    net_salary DOUBLE
);

How to Run GUI Version
Open the GUI project in Eclipse or IntelliJ IDEA.
Configure the MySQL database.
Add MySQL Connector/J to the project build path.
Update database connection details in DBConnection.java.
Run LoginWindow.java.
Log in and access the employee management dashboard.
Login Credentials

The current version uses hardcoded credentials in LoginWindow.java.

Username	Password
admin	admin

CLI Version – Workforce Manager

The CLI version provides a menu-driven interface for managing employee information using Java File Handling.

Console Menu
text
*******************************************
              Workforce Manager
*******************************************

                Satyam Kushwaha

-------------------------------------------

Press 1 : To Add Employee Details
Press 2 : To View Employee Details
Press 3 : To Remove an Employee
Press 4 : To Update Employee Details
Press 5 : To Exit the EMS Portal

How to Run CLI Version

Navigate to the CLI project directory.

Compile:

bash
javac WorkforceManager.java


Run:

bash
java WorkforceManager


Employee information is stored in individual .txt files.

Key Learning Outcomes
Implemented Object-Oriented Programming concepts using Java.
Developed CRUD operations for employee management.
Implemented JDBC connectivity between Java and MySQL.
Used Java Swing to develop an interactive desktop application.
Applied Java File Handling for persistent employee data storage.
Implemented basic payroll calculations using Java.
Worked with database operations and exception handling.
Future Enhancements
Implement Spring Boot REST APIs.
Add role-based authentication and authorization.
Integrate a web-based employee management dashboard.
Generate downloadable employee salary reports.
Add employee attendance and leave management.
Improve security using password hashing and database-based authentication.
Developer

Satyam Kushwaha

GitHub: https://github.com/Satyamkus

Project Repository: https://github.com/Satyamkus/Workforce-Manager

Conclusion

Workforce Manager demonstrates two approaches to employee management using Java: a GUI-based payroll management application and a console-based employee management application.
