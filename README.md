# Driving License Management System

### 

# Driving & Vehicle License Department (DVLD)

## 1. Project Overview

The Driving & Vehicle License Department (DVLD) is a desktop-based management system designed to automate and organize driving-license operations and administrative services.

The system provides a centralized platform for managing individuals, user accounts, driving-license applications, examinations, and license issuance. It enables authorized employees to process applications, schedule examinations, track application statuses, and manage different types of driving-license services.

The system also maintains individuals' information and their complete driving-license history, ensuring that multiple applications and licenses are associated with a single person without duplicating personal records.

## 2. Problems Solved

The system addresses several challenges associated with traditional, manual driving-license administration:

| Problem | Solution |
|---|---|
| Disorganized Personal Records | Centralizes individuals' information and prevents duplicate records using unique national identification numbers. |
| Manual Application Processing | Automates the management and tracking of driving-license applications and their statuses. |
| Complicated License Issuance | Organizes the licensing process by enforcing eligibility requirements, examination sequences, and license-class conditions. |
| Inefficient Examination Management | Provides examination scheduling, result tracking, and re-examination management. |
| Difficult License Renewal and Replacement | Simplifies license renewal, replacement of lost or damaged licenses, and other licensing services. |
| Lack of Access Control | Implements authentication and authorization to restrict system access based on user accounts and assigned permissions. |
| Inconsistent Administrative Operations | Provides centralized management of users, people, applications, license classes, examination fees, and administrative settings. |
| Lack of Operational Accountability | Records administrative activities, including the user responsible for performing each operation and its date. |

## 3. Main Application Features

### A. People Management
- Add, update, delete, and search for individuals.
- Search using the national identification number.
- Store personal information, including name, date of birth, address, phone number, email, nationality, and personal photo.
- Prevent duplicate individuals using their national identification numbers.

### B. User & Access Management
- Create and manage system user accounts.
- Associate system users with existing individuals.
- Authenticate users using username and password.
- Update and delete user accounts.
- Activate, freeze, and manage user accounts.
- Assign permissions and access privileges to users.

### C. Application Management
- Create and manage driving-license service applications.
- Track application numbers, dates, applicants, fees, and statuses.
- Search applications by application number or national identification number.
- Filter applications based on their status.
- Manage different application types and their associated fees.

### D. Driving License Classes Management
- Manage driving-license categories and their requirements.
- Configure minimum age requirements.
- Configure license validity periods and fees.
- Support seven license categories, including motorcycles, private vehicles, commercial vehicles, agricultural vehicles, buses, and heavy vehicles.
- Validate eligibility before accepting applications.

### E. Examination Management
- Schedule and manage the required examinations.
- Record examination dates and results.
- Support three examination types:
  - Vision Test.
  - Written Test.
  - Practical Driving Test.
- Enforce the required examination sequence.
- Allow applicants who fail an examination to schedule and pay for a re-examination.

### F. Driving License Services

The system supports seven major licensing services:

1. **New Driving License:** Apply for a driving license for the first time after satisfying eligibility requirements and passing the required examinations.
2. **Re-Take Test:** Schedule another examination after failing a previous attempt.
3. **License Renewal:** Renew an existing driving license after meeting renewal requirements.
4. **Replacement for Lost License:** Issue a replacement for a lost driving license after validating its status.
5. **Replacement for Damaged License:** Issue a replacement for a damaged driving license.
6. **Release Detained License:** Release a detained driving license after paying the required fine.
7. **International Driving License:** Issue an international driving license to eligible holders of valid domestic licenses.

### G. License Management
- Issue driving licenses after satisfying all required conditions.
- Generate unique license numbers.
- Store license holder information and license photographs.
- Track issue and expiration dates.
- Maintain license categories and issuance types.
- View a person's existing licenses using their national identification number or license number.
- Maintain previously issued licenses and their history.

### H. Administrative Management
- Manage application types and their fees.
- Manage examination fees.
- Configure driving-license class requirements and fees.
- Manage detained licenses, including detention reasons, dates, and fines.
- Track administrative operations and the users responsible for them.

## 4. Architecture & Technologies

### Three-Tier Architecture

The application follows a **Three-Tier Architecture** to separate responsibilities, organize the codebase, and improve maintainability.

| Layer | Responsibility |
|---|---|
| Presentation Layer | Windows Forms (WinForms) provides the graphical user interface and handles user interactions. |
| Business Logic Layer | Contains business rules, validation, application workflows, and communication between the presentation and data access layers. |
| Data Access Layer | Uses ADO.NET to communicate with Microsoft SQL Server and perform database operations. |

### Technologies Used

| Category | Technology |
|---|---|
| Programming Language | C# |
| Framework | .NET Framework |
| Desktop Application | Windows Forms (WinForms) |
| Database | Microsoft SQL Server |
| Data Access | ADO.NET |
| Architecture | Three-Tier Architecture |
| Authentication | Username and Password Authentication |
| Authorization | Role-Based Access Control / User Permissions |

## 5. Project Objectives

The main objective of this project is to develop a structured and reliable desktop application that simplifies driving-license administration through centralized data management, automated application workflows, examination tracking, and controlled access to administrative services.

The project also provides practical experience in building database-driven desktop applications using C#, Windows Forms, ADO.NET, and SQL Server while applying software engineering principles such as separation of concerns, authentication, authorization, and business-rule validation.


## 5. How to Run the Application

Follow these steps to configure and run the Driving & Vehicle License Department (DVLD) application locally.

### Prerequisites

Make sure the following tools are installed:

- [Visual Studio](https://visualstudio.microsoft.com/) with the .NET desktop development workload.
- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server).
- [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install).

### Step 1: Clone the Repository

Clone the project to your local machine:

```bash
git clone YOUR_REPOSITORY_URL
```

Open the solution file (`.sln`) using Visual Studio.

### Step 2: Configure the Database

1. Open SQL Server Management Studio (SSMS).
2. Connect to your SQL Server instance.
3. Locate the database script included in the repository.
4. Execute the SQL script to create the database, tables, relationships, and initial data.

### Step 3: Configure the Database Connection

1. Open the `DataAccessLayer` project.
2. Locate the database connection configuration.
3. Update the connection string with your SQL Server instance details.

Make sure the connection string points to the database created in the previous step.

### Step 4: Build the Solution

1. Open the solution in Visual Studio.
2. Restore the required NuGet packages.
3. Build the solution and ensure there are no compilation errors.

### Step 5: Run the Application

1. Set the WinForms presentation project as the startup project.
2. Run the application using Visual Studio (`F5` or `Ctrl + F5`).
3. Log in using the initial credentials if provided in the database or project documentation.

### Step 6: Verify the Application

After launching the application, verify that:

- The application connects successfully to SQL Server.
- User authentication works correctly.
- You can access the available features according to your permissions.
- Database operations such as adding, updating, searching, and deleting records work correctly.

**The DVLD application is now ready to use!**


### feature Demo

1-Login

![Image](https://github.com/user-attachments/assets/f1c7b4d6-a851-4cc0-ba86-55776dc7209f)


Main Page 

![Image](https://github.com/user-attachments/assets/89a93ea1-3d16-479a-8868-3c66365fd797)
![Image](https://github.com/user-attachments/assets/c9fa43cf-0f4e-470a-8f66-6f5217c177fd)



2- Manage People

![Image](https://github.com/user-attachments/assets/9fd2963a-cf1a-4ab9-ae13-21ba02956138)
![Image](https://github.com/user-attachments/assets/13bb20d6-dc3d-4073-889b-289c5949e107)

3- manage User 
![Image](https://github.com/user-attachments/assets/cca02f1e-79ff-43bd-ac41-a3695d20b0e1)
![Image](https://github.com/user-attachments/assets/74dd6d67-512a-49e6-9b44-b3a36d898201)

4- issue driving license 

![Image](https://github.com/user-attachments/assets/310ddf64-0635-4a14-b8e9-c2f6efe01146)
![Image](https://github.com/user-attachments/assets/b0e5e9e6-ed2c-40ec-a41c-6e1bb1d26a20)

5- Manage Local&International License 

![Image](https://github.com/user-attachments/assets/5cf30e83-09b4-4473-92dc-c9d394e11b59)
