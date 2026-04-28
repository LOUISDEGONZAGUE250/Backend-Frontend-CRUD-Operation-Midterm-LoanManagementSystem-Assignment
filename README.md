# 🏦 Loan Management Full-Stack System

A professional, comprehensive, and modular **Loan Management System** built for the Midterm Practical Assignment. This application provides a complete solution for managing loans, users, assets, and geographical infrastructure through a synchronized Spring Boot backend and React frontend.

---

## 🌟 Key Features

### 1. 📂 Core Management Modules
- **Location Infrastructure**: Manage hierarchical geographical branches (Province, District, Branch) with unique codes.
- **User Management**: Full-featured user system with roles (Admin, Manager, Borrower) and detailed user profiles.
- **Loan Portfolio**: Track loan applications, interest rates, term months, and approval statuses.
- **Financial Tracking**: Manage Loan Types (custom interest rates) and Payment logs for specific loans.
- **Asset Management**: Track physical assets, serial numbers, acquisition dates, and ownership tags.
- **Guarantor System**: Register and link guarantors to loan applications for security.

### 2. 🎨 User Experience (UI/UX)
- **Royal Blue Design System**: A clean, professional aesthetic based on enterprise standards.
- **Striped Data Tables**: High-readability tables with "Update", "Delete", and "View" functionality.
- **Responsive Layout**: A top-navigation architecture optimized for desktop administration.
- **Real-time Feedback**: Dynamic error handling and success notifications during CRUD operations.

---

## 🏗️ Technical Architecture

### **Backend: Spring Boot (Java)**
- **Framework**: Spring Boot 3.x
- **Persistence**: Spring Data JPA with PostgreSQL
- **Logic**: Modular Controller-Service-Repository pattern.
- **Port**: `8082`
- **Key Entities**: `User`, `Location`, `Loan`, `Payment`, `Asset`, `Guarantor`, `Tag`, `LoanTyper`.

### **Frontend: React.js**
- **Library**: React 18
- **Styling**: Vanilla CSS with a custom "Royal Blue" design system.
- **API Communication**: Axios (interceptors configured for local backend).
- **Icons**: Lucide-React
- **Port**: `3000`

---

## 🚀 Getting Started

### Prerequisites
- **Java 17+**
- **Node.js 16+**
- **PostgreSQL** (Active database: `loan_db`)

### 1. Backend Setup
```bash
cd LoanManagementSystem
# Update application.properties with your DB credentials
mvn spring-boot:run
```

### 2. Frontend Setup
```bash
cd loan-management-system
npm install
npm start
```

---

## 📊 Database Relationship Logic
The system implements complex relational mappings to ensure data integrity:
- **One-to-One**: `User` ↔ `UserProfile`
- **One-to-Many**: `Location` ↔ `User`, `User` ↔ `Loan`, `Loan` ↔ `Payment`
- **Many-to-Many**: `Asset` ↔ `Tag`

---

## 📑 API Endpoints Overview

| Module | Endpoint | Methods |
| :--- | :--- | :--- |
| **Locations** | `/api/locations` | GET, POST, PUT, DELETE |
| **Users** | `/api/users` | GET, POST, PUT, DELETE, LOGIN |
| **Loans** | `/api/loans` | GET, POST, PUT, DELETE |
| **Assets** | `/api/assets` | GET, POST, PUT, DELETE |
| **Payments** | `/api/payments` | GET, POST, PUT, DELETE |

---

## 📜 Credits
Developed as part of the **Midterm Assignment 2026**.
**Author**: [LOUIS DE GONZAGUE](https://github.com/LOUISDEGONZAGUE250)
**Version**: 1.0.4 - Full System Release
