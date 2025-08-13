# 🏥 Hospital Management System (SQL Project)

## 📌 Overview
This project is a **SQL database implementation** of a Hospital Management System.  
It manages hospital operations like **patient records, employee details, appointments, billing, lab tests, and feedback**.  
The database design follows **best practices** with normalization and clear relationships between entities.

## 🎯 Objectives
- Maintain **patient** and **employee** information.
- Manage **appointments**, **billing**, and **lab test results**.
- Store **feedback** from patients about hospital staff.
- Generate **reports** for better insights.

## 🛠 Features
- **Employee Management** (Admin, Doctor, Nurse, Lab Assistant).
- **Patient Management** (Demographics, Address, Visit History).
- **Appointments** with multiple doctors and departments.
- **Billing System** (Insurance, Attendant, Lab Bills, etc.).
- **Lab Tests** linked to patient visits.
- **Feedback System** for quality improvement.

## 🗂 Database Schema
The system includes the following tables:
1. **Department**
2. **Employee**
3. **Patient**
4. **Appointment**
5. **Billing**
6. **LabTest**
7. **Feedback**

## 📊 Entity Relationship Diagram (ERD)
![ER Diagram](hospital_management_system_ERD.png)

## 📋 Business Rules
- Each **Department** can have multiple Employees.
- Each **Doctor** can handle multiple **Appointments**.
- Each **Patient** can have multiple **Appointments**, **Bills**, and **Lab Tests**.
- **Feedback** is linked to both **Patients** and **Employees**.

## 📜 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Hospital-Management-System.git
   ```
2. Open the `hospital_management_system.sql` file in your SQL environment (MySQL, PostgreSQL, etc.).
3. Execute the script to create all tables and relationships.
4. Insert sample data and run queries to test.

## 📄 License
This project is licensed under the **MIT License** – free to use and modify.

## ✨ Author
Developed by Sameer bihari 
