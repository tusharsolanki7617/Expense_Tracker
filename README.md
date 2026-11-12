# 💰 Expense Tracker

A modern **personal finance management web application** built using **ASP.NET Web Forms and C#**.

Expense Tracker helps users organize and manage their financial activities in one centralized platform. Users can manage **income, expenses, budgets, transactions, bill reminders, subscriptions, loans, currencies, and personal notes** efficiently.

The project is designed to simplify everyday money management by providing an organized interface for recording financial activities and reviewing important financial information.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [Application Pages](#-application-pages)
- [Project Architecture](#️-project-architecture)
- [Project Structure](#-project-structure)
- [Technology Stack](#️-technology-stack)
- [How It Works](#️-how-it-works)
- [Installation and Setup](#-installation-and-setup)
- [Future Enhancements](#-future-enhancements)
- [Project Purpose](#-project-purpose)
- [Repository](#-repository)

---

## 📖 Project Overview

Managing personal finances can become challenging when income, expenses, bills, subscriptions, budgets, and loans are tracked separately.

**Expense Tracker** provides a centralized web-based platform where users can organize their financial information in one place.

The application includes dedicated pages for:

- Recording income and expenses
- Managing transactions
- Organizing financial categories
- Monitoring budgets
- Tracking bills and subscriptions
- Managing loan information
- Maintaining personal notes and reminders

The **Dashboard** acts as the central hub of the application, providing users with quick access to major financial management features.

The project uses **ASP.NET Web Forms** for developing interactive web pages and **C#** for handling application logic, events, and backend operations.

---

## 🎯 Objectives

The main objectives of the project are:

- Simplify daily income and expense tracking.
- Organize financial records efficiently.
- Help users manage and monitor budgets.
- Provide a centralized dashboard for financial activities.
- Make transaction records easier to search and review.
- Keep bills, subscriptions, and loans organized.
- Provide user registration, login, and profile management.
- Improve the overall organization of personal financial information.

---

## 🚀 Key Features

### 🔐 1. User Authentication

- User registration.
- Secure login functionality.
- User profile management.
- Session-based access control where implemented.

---

### 📊 2. Dashboard

- Centralized access to major application features.
- Financial overview and summary information.
- Quick navigation between finance management modules.

---

### 💵 3. Income Management

- Record income entries.
- Store income-related information.
- Review previously recorded income.

---

### 💸 4. Expense Management

- Record daily expenses.
- Enter transaction details.
- Maintain organized expense records.
- Track spending activities.

---

### 📜 5. Transaction History

- View income and expense transactions.
- Review financial records in one place.
- Search available transaction records.

---

### 💰 6. Budget Management

- Create and manage budget information.
- Organize planned financial spending.
- Monitor budget-related records based on implemented functionality.

---

### 🗂️ 7. Category Management

- Organize expenses using categories.
- Maintain structured financial records.
- Make transactions easier to review and manage.

---

### 🔔 8. Bill Reminders

- Maintain bill-related information.
- Organize upcoming payment reminders.
- Help users keep track of important payments.

---

### 🔄 9. Subscription Management

- Maintain subscription information.
- Track recurring services and expenses.
- Keep subscription records organized.

---

### 🏦 10. Loan Tracker

- Maintain loan-related records.
- Organize loan information.
- Review financial obligations more easily.

---

### 💱 11. Currency Management

- Access available currency options.
- Manage currency-related information supported by the application.

---

### 📝 12. Notes and Memos

- Create and maintain personal notes.
- Store useful financial reminders.
- Keep additional financial information organized.

---

### 🔎 13. Search Functionality

- Search available financial records.
- Locate relevant information using the implemented search functionality.

---

## 📱 Application Pages

| Page | Purpose |
|---|---|
| `Login.aspx` | User authentication and login |
| `Register.aspx` | New account registration |
| `Dashboard.aspx` | Main financial dashboard |
| `Income.aspx` | Income management |
| `LogExpense.aspx` | Record and manage expenses |
| `Transactions.aspx` | View transaction history |
| `Budget.aspx` | Budget management |
| `Categories.aspx` | Manage financial categories |
| `Search.aspx` | Search financial information |
| `BillReminders.aspx` | Manage bill reminders |
| `Subscriptions.aspx` | Manage subscriptions |
| `LoanTracker.aspx` | Track loan information |
| `Currency.aspx` | Currency management |
| `NotesMemos.aspx` | Personal notes and memos |
| `Profile.aspx` | User profile management |

---

## 🏗️ Project Architecture

The application follows the **ASP.NET Web Forms Page and Code-Behind architecture**.

```text
┌───────────────┐
│     User      │
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  Web Browser  │
└───────┬───────┘
        │
        ▼
┌────────────────────────────┐
│ ASP.NET Web Forms Pages    │
│         (.aspx)            │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│   C# Code-Behind Files     │
│        (.aspx.cs)          │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│      Services / Models     │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│        Data Storage        │
└────────────────────────────┘
```

### Architecture Components

#### 🎨 Presentation Layer
The `.aspx` pages provide the user interface and collect user input.

#### ⚙️ Application Logic
The `.aspx.cs` code-behind files handle page events, validation, and application logic.

#### 📦 Models
Models represent application data and related structures.

#### 🔧 Services
Services provide reusable operations and supporting functionality.

#### 🗄️ Data Storage
The configured data-storage mechanism stores application information.

> **Note:** The exact database structure and service implementation depend on the current source code configuration.

---

## 📂 Project Structure

```text
Expense_Tracker/
│
├── App_Data/
│   └── Application data files and database resources
│
├── Content/
│   └── CSS stylesheets and other static resources
│
├── Models/
│   └── Application data models
│
├── Properties/
│   └── Project configuration files
│
├── Services/
│   └── Reusable application services
│
├── Login.aspx
├── Login.aspx.cs
├── Login.aspx.designer.cs
│
├── Register.aspx
├── Register.aspx.cs
├── Register.aspx.designer.cs
│
├── Dashboard.aspx
├── Dashboard.aspx.cs
├── Dashboard.aspx.designer.cs
│
├── Income.aspx
├── Income.aspx.cs
│
├── LogExpense.aspx
├── LogExpense.aspx.cs
│
├── Transactions.aspx
├── Transactions.aspx.cs
│
├── Budget.aspx
├── Budget.aspx.cs
│
├── Categories.aspx
├── Categories.aspx.cs
│
├── Search.aspx
├── Search.aspx.cs
│
├── BillReminders.aspx
├── Subscriptions.aspx
├── LoanTracker.aspx
├── Currency.aspx
├── NotesMemos.aspx
├── Profile.aspx
│
├── Web.config
├── packages.config
├── Expense_Tracker.csproj
└── README.md
```

> **Note:** This structure is a simplified overview of the project. Additional `.designer.cs` files, configuration files, resources, and supporting files may also be present in the repository.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **ASP.NET Web Forms** | Web application framework |
| **C#** | Application logic and event handling |
| **HTML** | Page structure |
| **CSS** | User interface styling |
| **JavaScript** | Client-side interactions |
| **.NET Framework** | Application runtime and libraries |
| **Visual Studio** | Development environment |

---

## ⚙️ How It Works

1. The user opens the application in a web browser.
2. The user registers a new account or logs into an existing account.
3. The dashboard provides access to different financial management modules.
4. The user records income and expenses.
5. Financial transactions can be reviewed and searched.
6. Users manage budgets and financial categories.
7. Additional financial information such as bills, subscriptions, loans, and notes can be organized.
8. The C# application logic processes user actions and interacts with the configured data-storage layer.

---

## 💻 Installation and Setup

### Prerequisites

Before running the project, make sure you have:

- A **Windows environment** compatible with the project's target .NET Framework.
- **Visual Studio** with ASP.NET and .NET Framework development components installed.
- Required **NuGet packages**.
- The configured database or other data-storage dependencies, if required.

---

### Installation Steps

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/tusharsolanki7617/Expense_Tracker.git
```

#### 2️⃣ Navigate to the Project Folder

```bash
cd Expense_Tracker
```

#### 3️⃣ Open the Project

Open the following project file using a compatible version of Visual Studio:

```text
Expense_Tracker.csproj
```

#### 4️⃣ Restore NuGet Packages

Restore all required project dependencies using Visual Studio's NuGet Package Manager.

#### 5️⃣ Configure the Application

Review the `Web.config` file and configure:

- Database connections
- Application settings
- Required configuration values

#### 6️⃣ Build the Project

Build the solution and resolve any missing dependencies or framework-related issues.

#### 7️⃣ Run the Application

Run the project using Visual Studio's supported ASP.NET development configuration.

---

### 🍎 macOS Compatibility Note

This project uses **ASP.NET Web Forms and the .NET Framework**, which are primarily designed for the Windows environment.

For the most reliable development and execution experience, use a compatible **Windows environment with Visual Studio**.

Modern macOS development tools generally do not provide full support for running traditional ASP.NET Web Forms projects directly.

---

## 🔮 Future Enhancements

The following features can be considered for future versions:

- 📊 Add financial charts and spending analytics.
- 📈 Improve monthly and yearly financial reports.
- 📄 Add CSV and PDF report exports.
- 🔔 Add advanced notifications and reminders.
- 🔎 Improve transaction search and filtering.
- 📱 Enhance mobile responsiveness.
- 🔐 Strengthen authentication and data protection.
- ✅ Improve validation and error handling.
- 🧪 Add automated testing for important application features.
- 📊 Add more detailed budget and spending analysis.

---

## 🎓 Project Purpose

**Expense Tracker** is a software development project created to apply important web development and programming concepts in a practical application.

The project demonstrates:

- Multi-page web application development.
- ASP.NET Web Forms architecture.
- C# code-behind programming.
- User authentication concepts.
- CRUD-based financial management features.
- Reusable services and models.
- Structured organization of a web application.

The project focuses on building a practical solution for organizing personal financial information in a simple and structured way.

---

## 👨‍💻 Developer

**Tushar Solanki**

- 🎓 B.Tech Computer Engineering Student
- 💻 Web Developer
- 🌐 GitHub: [tusharsolanki7617](https://github.com/tusharsolanki7617)
- 💼 LinkedIn: [Tushar Solanki](https://www.linkedin.com/in/tusharssolanki)

---

## 🔗 Repository

[Expense Tracker – GitHub Repository](https://github.com/tusharsolanki7617/Expense_Tracker?utm_source=chatgpt.com)

---

⭐ **If you find this project useful, consider giving the repository a star!**

