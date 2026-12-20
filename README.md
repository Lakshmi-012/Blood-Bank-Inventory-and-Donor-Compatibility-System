# Blood Bank Inventory and Donor Compatibility System

## Overview

The **Blood Bank Inventory and Donor Compatibility System** is a Java-based console application designed to simplify blood bank operations. It manages donor information, tracks blood inventory, checks blood group compatibility, and handles blood collection and issuance.

The system also includes donor eligibility validation and automatic expiry monitoring to maintain proper blood inventory management.

## Features

- **Donor Registration:** Register donors with their personal details and blood groups.
- **Blood Collection:** Collect blood from registered donors after checking eligibility.
- **Blood Issuance:** Issue compatible blood units to patients based on availability.
- **Blood Group Compatibility:** Check whether one blood group can donate to another.
- **Inventory Management:** View blood stock summaries and individual blood unit details.
- **Compatible Donor Search:** Find eligible donors for a particular recipient blood group.
- **Donor Eligibility:** Validate donor age (18–65 years) and a minimum 90-day gap between donations.
- **Expiry Monitoring:** Automatically monitor and remove expired blood units using a background thread.
- **Exception Handling:** Handle incompatible blood groups and insufficient blood stock.
- **FIFO Inventory Management:** Prioritize blood units based on expiry dates.

## Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Java Collections Framework
- Exception Handling
- Multithreading
- Java Date and Time API

## Project Structure

```text
BloodBankSystem/
│
└── src/
    └── com/
        └── bloodbank/
            ├── app/
            │   ├── BloodBankApp.java
            │   └── ExpiryMonitor.java
            │
            └── model/
                ├── BloodBank.java
                ├── BloodGroup.java
                ├── BloodUnit.java
                ├── Person.java
                ├── Donor.java
                ├── Patient.java
                ├── Trackable.java
                ├── IncompatibleBloodException.java
                └── InsufficientStockException.java
```

## Available Operations

1. Register Donor
2. Collect Blood from Donor
3. Issue Blood to Patient
4. View Stock Summary
5. View All Blood Units
6. Find Compatible Eligible Donors
7. Check Blood Group Compatibility
8. View Registered Donors
9. Exit

## How to Run

### Prerequisites
- Java Development Kit (JDK 8 or above)
- VS Code, IntelliJ IDEA, Eclipse, or any Java-supported IDE

### Steps

1. Clone the repository:

```bash
git clone https://github.com/your-username/BloodBankSystem.git
```

2. Navigate to the project directory:

```bash
cd BloodBankSystem
```

3. Compile the Java source files:

```bash
javac -d out src/com/bloodbank/model/*.java src/com/bloodbank/app/*.java
```

4. Run the application:

```bash
java -cp out com.bloodbank.app.BloodBankApp
```

## Concepts Implemented

This project demonstrates several core Java programming concepts:

- Classes and Objects
- Inheritance
- Abstraction
- Interfaces
- Encapsulation
- Enumerations
- Java Collections (Map, List, EnumMap, LinkedHashMap)
- Custom Exception Handling
- Multithreading
- Synchronization
- Date and Time Handling

## Future Enhancements

- Graphical User Interface (GUI)
- Database integration for permanent data storage
- Patient registration and history management
- User authentication and role-based access
- Blood donation request notifications

## Author

Developed as a Java programming project.

---

**Note:** This is an educational console-based project. It is intended to demonstrate Java programming concepts and blood bank inventory management logic.
