# 🍱 Excess Food Management System

\<p align="center">   \<b>A Web-Based Platform for Reducing Food Waste and Redistributing Surplus Food\</b> \</p>

## 📌 Project Overview

The **Excess Food Management System** is a database-driven web application developed as a 4th-semester Database Management Systems (DBMS) mini project.

The main objective of this project is to reduce food wastage by connecting food donors with people and organizations in need of food.

The system provides a centralized platform where donors can donate surplus food, administrators can manage donations and assign delivery personnel, and delivery personnel can transport food to designated recipients such as NGOs, orphanages, bus stands, and railway stations.

The application uses **PHP** for server-side processing and **MySQL** for storing and managing data.

## 🎯 Objectives

- Reduce food wastage by encouraging food donations.
- Connect food donors with organizations and people in need.
- Provide an organized platform for managing food donations.
- Enable administrators to manage donations and delivery assignments.
- Maintain records of food donations and delivery activities.
- Promote social responsibility and sustainable food distribution.

## 🛠️ Technologies Used

| Technology | Purpose                       |
| ---------- | ----------------------------- |
| HTML5      | Web page structure            |
| CSS3       | Styling and layout            |
| JavaScript | Client-side interactions      |
| PHP        | Backend development           |
| MySQL      | Database management           |
| XAMPP      | Local development environment |
| Apache     | Web server                    |
| phpMyAdmin | Database administration       |

## 🏗️ System Architecture

The project follows a **three-tier web application architecture** consisting of the Presentation Layer, Application Layer, and Database Layer.

### Architecture Diagram

```mermaid
flowchart TB
    U[Users]

    subgraph PL[Presentation Layer]
        P[HTML, CSS and JavaScript]
        UI[Web Pages and User Interface]
        P --> UI
    end

    subgraph AL[Application Layer]
        PHP[PHP Backend]
        AUTH[Authentication]
        DON[Donation Management]
        ADM[Admin Management]
        DEL[Delivery Management]
        FB[Feedback Management]
        PAY[Payment-related Pages]

        PHP --> AUTH
        PHP --> DON
        PHP --> ADM
        PHP --> DEL
        PHP --> FB
        PHP --> PAY
    end

    subgraph DL[Database Layer]
        DB[(MySQL Database)]
        UR[User Records]
        DR[Donation Records]
        RR[Recipient Records]
        DLR[Delivery Records]

        DB --> UR
        DB --> DR
        DB --> RR
        DB --> DLR
    end

    U --> P
    UI --> PHP
    AUTH --> DB
    DON --> DB
    ADM --> DB
    DEL --> DB
    FB --> DB
    PAY --> DB
```

### Architecture Explanation

**1. Presentation Layer (Frontend)**

- HTML is used to structure web pages.
- CSS provides styling and layout.
- JavaScript handles client-side interactions.
- Users interact with the application through registration, login, donation, and other pages.

**2. Application Layer (Backend)**

- PHP processes user requests.
- Handles registration and login.
- Processes food donation submissions.
- Manages administrator operations.
- Handles delivery assignments and status updates.
- Communicates with the MySQL database.

**3. Database Layer**

- MySQL stores application data.
- Maintains user and donation records.
- Stores recipient and delivery information.
- Maintains relationships between different entities.
- Supports data consistency through relational database design.

## 👥 Main Modules

### 1. Donor Module

Donors can:

- Register and log in to the application.
- Donate surplus food.
- Enter food details, quantity, expiry time, and pickup address.
- Submit donation requests.
- View their previous donation records.
- Provide feedback.

### 2. Admin Module

The administrator manages the overall application.

Features include:

- Manage registered users.
- View and manage food donations.
- Assign delivery personnel.
- Manage recipients.
- Monitor donation and delivery activities.
- View feedback and maintain records.

### 3. Delivery Personnel Module

Delivery personnel are responsible for transporting donated food.

Features include:

- View assigned delivery tasks.
- Check food pickup information.
- View recipient and drop-off details.
- Update delivery status.
- Track assigned deliveries.

### 4. Recipient Module

The system supports different recipient categories:

- NGOs
- Orphanages
- Bus stands
- Railway stations

These recipients receive surplus food through the donation and delivery process.

### 5. Feedback Module

- Allows users to provide feedback.
- Stores feedback in the database.
- Helps monitor the quality of the donation and delivery process.

### 6. Payment Module

The project contains separate payment-related PHP pages for:

- UPI payment
- Mastercard payment
- Visa payment

These pages are included in the project structure.

## 🔄 System Workflow

The following flowchart illustrates the process of donating surplus food and delivering it to the selected recipient.

### Workflow Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Donor Registration / Login]
    B --> C[Submit Food Donation Details]
    C --> D[Store Donation Details in MySQL]
    D --> E[Admin Reviews and Manages Donation]
    E --> F[Admin Assigns Delivery Personnel]
    F --> G[Delivery Personnel Views Assigned Task]
    G --> H[Collect Food from Donor]
    H --> I[Deliver Food to Selected Recipient]
    I --> J[Update Delivery Status]
    J --> K{Feedback Provided?}
    K -->|Yes| L[Submit and Store Feedback]
    K -->|No| M([End])
    L --> M
```

### Workflow Description

1. The donor registers or logs into the application.
2. The donor submits surplus food details, including quantity, expiry time, and pickup address.
3. The application stores the donation information in the MySQL database.
4. The administrator reviews and manages the donation.
5. The administrator assigns delivery personnel.
6. Delivery personnel view their assigned tasks and pickup information.
7. The donated food is collected from the donor.
8. The food is transported to the selected recipient.
9. The delivery personnel update the delivery status.
10. Users can optionally submit feedback about their experience.

## 🗄️ Database Design

The application uses **MySQL** as its relational database management system.

The database is designed to organize user information, donation records, recipient details, and delivery information.

### Database Tables

The project documents the following 10 tables:

| Table Name         | Description                                  |
| ------------------ | -------------------------------------------- |
| `users`            | Stores donor/user information                |
| `user_feedback`    | Stores feedback submitted by users           |
| `food_donations`   | Stores food donation details                 |
| `ngos`             | Stores NGO information                       |
| `orphanages`       | Stores orphanage information                 |
| `bus_stands`       | Stores bus stand recipient information       |
| `railway_stations` | Stores railway station information           |
| `recipients`       | Stores recipient and destination information |
| `admin`            | Stores administrator information             |
| `delivery_persons` | Stores delivery personnel information        |

### Database Normalization

The database is designed with normalization up to **Third Normal Form (3NF)**.

- **First Normal Form (1NF):** Ensures atomic values in database columns.
- **Second Normal Form (2NF):** Removes partial dependencies.
- **Third Normal Form (3NF):** Removes transitive dependencies.

Primary keys and foreign keys are used to maintain relationships and improve data consistency.

## 📂 Project Structure

```text
Excess-Food-Management-System/
│
├── admin/
│   └── Admin module files
│
├── chatbot/
│   └── Chatbot-related files
│
├── database/
│   └── Database files
│
├── delivery/
│   └── Delivery module files
│
├── img/
│   └── Images and other assets
│
├── about.html
├── contact.html
├── delivery.html
├── donations.php
├── feedback.php
├── fooddonate.css
├── fooddonateform.php
├── get_delivery_persons.php
├── get_recipients.php
├── home.css
├── home.php
├── index.html
├── login.js
├── login.php
├── loginstyle.css
├── logout.php
├── mastercard_payment.php
├── profile.css
├── profile.php
├── register.php
├── submit_donation.php
├── upi_payment.php
├── visa_payment.php
├── connection.php
│
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project on your local computer.

### Prerequisites

Install the following software:

- XAMPP Server
- Web browser (Google Chrome recommended)
- Code editor (Visual Studio Code recommended)
- Git (optional)

### Step 1: Clone the Repository

Open your terminal or command prompt and execute:

```bash
git clone https://github.com/rsouparnika/Excess-Food-Management-System.git
```

Alternatively, download the repository as a ZIP file from GitHub and extract it.

### Step 2: Move the Project to XAMPP

Copy the extracted project folder into the XAMPP `htdocs` directory.

For Windows:

```text
C:\xampp\htdocs\Excess-Food-Management-System
```

### Step 3: Start XAMPP

1. Open the XAMPP Control Panel.
2. Start the Apache server.
3. Start the MySQL server.
4. Ensure both services are running successfully.

### Step 4: Create the Database

1. Open your browser.
2. Visit:

```text
http://localhost/phpmyadmin/
```

3. Create a new database using the database name expected by the project.
4. Open the `database` folder in the downloaded project.
5. Locate the provided `.sql` file, if available.
6. Select the newly created database in phpMyAdmin.
7. Click the **Import** option.
8. Select the SQL file and click **Import** or **Go** to execute the SQL script.

**Note:** Use the actual database name and SQL filename provided in the project. If the database folder does not contain an SQL export, the database must be created using the supplied project schema.

### Step 5: Configure Database Connection

Open the `connection.php` file in your code editor.

Configure the database connection according to your local MySQL settings.

Example configuration:

```php
<?php

$servername = "localhost";
$username = "root";
$password = "";
$dbname = "your_database_name";

$conn = mysqli_connect(
    $servername,
    $username,
    $password,
    $dbname
);

if (!$conn) {
    die("Database connection failed: " . mysqli_connect_error());
}

?>
```

Replace `your_database_name` with the actual database name used in your setup.

If your MySQL username or password is different, update those values accordingly.

### Step 6: Run the Project

Open your browser and enter:

```text
http://localhost/Excess-Food-Management-System/
```

If the default page does not load, try:

```text
http://localhost/Excess-Food-Management-System/index.html
```

You can now explore the application and its available modules.

## 🧪 Testing the Application

After starting the application, test the following functionalities:

| Test Case           | Expected Result                       |
| ------------------- | ------------------------------------- |
| User registration   | New user account is created           |
| User login          | User can access the application       |
| Food donation       | Donation details are saved            |
| Admin login         | Admin dashboard is accessible         |
| Donation management | Admin can manage donation records     |
| Delivery assignment | Delivery personnel can be assigned    |
| Delivery status     | Delivery status can be updated        |
| Feedback submission | Feedback is stored                    |
| Profile management  | User profile information is displayed |

## 🚀 Future Enhancements

The project can be extended with the following features:

- GPS-based food pickup and delivery tracking.
- Real-time notifications for donors and delivery personnel.
- Mobile application integration.
- AI-based food demand prediction.
- Automatic matching of donors with nearby recipients.
- Food expiry alerts to prioritize urgent donations.
- Enhanced security using password hashing and role-based access control.
- Cloud-based deployment for wider accessibility.

## 🌍 Social Impact

The Excess Food Management System aims to create a connection between food donors and people in need.

By providing a structured platform for surplus food redistribution, the project supports:

- Reduction of food wastage.
- Better utilization of surplus food.
- Support for NGOs and orphanages.
- Improved food distribution management.
- Social responsibility and sustainable development.

## 📄 License

This project is intended for educational and academic purposes.

\<p align="center">
&#x20; \<b>Reducing Food Waste, Feeding Lives ❤️\</b>
\</p>
