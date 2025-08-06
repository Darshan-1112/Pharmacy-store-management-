# Ganesh Medical Store Management System

A Java-based pharmacy management system with MySQL database integration for medicine inventory, customer purchases, and administrative functions.

![System Overview](system-overview.png)

## Features

### 1. User Authentication
- **Customer Portal**:
  - Registration with validation (password strength, phone number)
  - Login functionality
- **Admin Portal**:
  - Admin registration and login
  - Secure authentication

### 2. Customer Operations
- View available medicines with details (price, quantity, expiry)
- Purchase medicines with quantity validation
- Remove items from cart
- Request unavailable medicines
- Generate bills with GST calculation
- Bill export to text file

### 3. Admin Operations
- Add new medicines to inventory
- Remove medicines
- Update medicine quantities
- View current stock
- Process customer requests
- Manage medicine details (manufacturing date, expiry, description)

### 4. Database Integration
- MySQL database for persistent storage
- Tables for:
  - Medicines (inventory)
  - Customers
  - Admins
  - Requests

## Prerequisites

- Java JDK 8 or higher
- MySQL Server
- MySQL Connector/J (JDBC driver)
- Basic database setup (see Installation)

## Installation

1. **Database Setup**:
   ```sql
   CREATE DATABASE pharmacy2;
   USE pharmacy2;
   
   CREATE TABLE medicines (
       m_id INT AUTO_INCREMENT PRIMARY KEY,
       m_name VARCHAR(100),
       m_price DOUBLE,
       m_quantity INT,
       m_mdate DATE,
       m_edate DATE,
       m_descr VARCHAR(255)
   );
   
   CREATE TABLE customer (
       cust_id VARCHAR(20) PRIMARY KEY,
       c_fname VARCHAR(50),
       c_lname VARCHAR(50),
       c_gender VARCHAR(10),
       c_birthdate DATE,
       c_phone VARCHAR(15),
       c_email VARCHAR(100),
       customer_pass VARCHAR(50),
       c_address VARCHAR(255))
   );
   
   CREATE TABLE admin (
       admin_id VARCHAR(20) PRIMARY KEY,
       a_fname VARCHAR(50),
       a_lname VARCHAR(50),
       a_gender VARCHAR(10),
       a_birthdate DATE,
       a_phone VARCHAR(15),
       a_email VARCHAR(100),
       admin_pass VARCHAR(50),
       a_address VARCHAR(255))
   );
   
   CREATE TABLE request_list (
       req_id INT AUTO_INCREMENT PRIMARY KEY,
       c_id VARCHAR(20),
       med_name VARCHAR(100),
       med_quan INT,
       status VARCHAR(20) DEFAULT 'Pending',
       FOREIGN KEY (c_id) REFERENCES customer(cust_id))
   );

Configure Database Connection:

Update connection details in the code:

java
con = DriverManager.getConnection("jdbc:mysql://localhost:3306/pharmacy2", "root", "");
Run the Application:

bash
javac Main.java
java Main
Usage
Start the System:

text
========>> Welcome to Ganesh MedicalStore Management System <<========
Select User Type:

Press [1] for Customer

Press [2] for Admin

Customer Functions:

Register/Login

Browse medicines

Make purchases

Request unavailable medicines

Generate bills

Admin Functions:

Manage medicine inventory

Process customer requests

Update stock quantities

Add/remove medicines

Code Structure
Medicines Class: Represents medicine entities with attributes

Purchase Class: Tracks customer purchases

Main Class: Contains all business logic and UI

Database connection handling

Customer operations

Admin operations

Utility methods

Important Methods
buyMedicine(): Handles medicine purchases

bill(): Generates bills with GST calculation

addNewMedicine(): Admin function to add stock

requestMedicine(): Customer function to request unavailable items

checkCustomerRequests(): Admin function to view/process requests