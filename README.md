# Menu-Based Employee Management System Using File Handling

## 📘 Objective
A Java program that demonstrates a **menu-driven Employee Management System** using file handling to add and display employee records.

---

## ⚙️ Features
- Menu-driven user interface with options:
  1. **Add Employee**
  2. **Display All Employees**
  3. **Exit Application**
- Stores data in `employees.txt` file.
- Uses **BufferedWriter** for writing and **BufferedReader** for reading.
- Demonstrates object-to-string conversion and parsing.
- Ensures persistent data storage between runs.

---

## 🧠 Concepts Covered
- **File Handling:** Reading and writing data using streams.
- **BufferedWriter & BufferedReader:** Efficient file I/O.
- **Persistent Storage:** Data remains after program termination.
- **Loop and Menu Design:** Continuous interaction until user exits.
- **Exception Handling:** Prevents crashes on missing files or invalid inputs.

---

## 🧩 Example Run
=== Employee Management System ===

Add Employee

Display All Employees

Exit
Enter your choice: 1
Enter Employee ID: 101
Enter Name: Alice
Enter Designation: Developer
Enter Salary: 55000
Employee added successfully!

=== Employee Management System ===
Enter your choice: 2

--- Employee Records ---
ID: 101 | Name: Alice | Designation: Developer | Salary: 55000.0

---

## 🖥️ How to Run
1. Save the file as `EmployeeManagement.java`.
2. Compile the program:
   ```bash
   javac EmployeeManagement.java

Run it:
java EmployeeManagement

Data will be stored in employees.txt in the same directory.

📄 Author
Chirayu Arora

🏷️ Tags
Java File Handling BufferedReader BufferedWriter Menu-Driven Employee Management