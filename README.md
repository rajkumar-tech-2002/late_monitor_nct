# 🚀 Late Attendance Monitor (NCT-SLAM)

[![PHP Version](https://img.shields.io/badge/PHP-8.x-777bb4?style=for-the-badge&logo=php)](https://www.php.net/)
[![Database](https://img.shields.io/badge/SQL%20Server-2019+-CC2927?style=for-the-badge&logo=microsoft-sql-server)](https://www.microsoft.com/en-us/sql-server/)
[![IIS](https://img.shields.io/badge/IIS-10.0-0078D7?style=for-the-badge&logo=windows)](https://www.iis.net/)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg?style=for-the-badge)](https://github.com/rajkumar-tech-2002/late_monitor_nct/graphs/commit-activity)

**NCT-SLAM** (Student Late Attendance Monitor) is a production-grade, high-performance web application designed for **Nandha College of Technology**. It automates the tracking of student late entries using hardware barcode scanning, replacing manual registers with a secure, digital, and real-time analytical ecosystem.

---

## 📖 Overview

### ⚠️ The Problem

Traditional attendance tracking for late-coming students involves manual paper logs, which are:

- **Time-consuming** for staff.
- **Prone to errors** and manipulations.
- **Difficult to analyze** for long-term trends or recurring offenders.

### ✅ The Solution

**NCT-SLAM** digitizes the entire lifecycle of late attendance:

1. **Student Scans ID**: A barcode scanner reads the ID card at the entrance.
2. **Instant Logging**: The system fetches student data from `Student_Master` and logs the entry with millisecond precision.
3. **Real-time Feedback**: The student sees their profile and current month's late statistics instantly.
4. **Administrative Oversight**: HODs and Admins can access rich dashboards to filter, export, and manage records.

---

## 🧠 System Architecture

### 📊 Architecture Diagram

```mermaid
graph TD
    subgraph Client_Layer
        Scanner[Barcode Scanner] -->|HID Input| Browser[Web Browser]
        Staff[Staff/HOD/Admin] -->|Interactive UI| Browser
    end

    subgraph Application_Layer
        Browser -->|AJAX/HTTPS| PHP_Server[PHP Backend]
        PHP_Server -->|Logic| Auth[Role Validation]
        PHP_Server -->|Analytics| ChartJS[Chart.js / DataTables]
    end

    subgraph Data_Layer
        PHP_Server -->|PDO sqlsrv| SQL_DB[(MS SQL Server)]
        SQL_DB --- SM[Student Master]
        SQL_DB --- LM[Late Entry Logs]
        SQL_DB --- US[Users Table]
    end

    subgraph Infrastructure
        PHP_Server --- IIS[IIS Server]
        IIS --- WebConfig[web.config]
    end
```

### 🏗️ Explanation

- **Data Flow**: Student IDs flow from hardware scanners as keyboard HID events into the browser, which sends asynchronous `POST` requests to the PHP backend.
- **Client-Server Interaction**: The frontend uses **Bootstrap 5** and **jQuery** for a responsive experience, while the backend utilizes **PHP PDO** for secure, parameterized database interactions.
- **Scaling Approach**: The system is designed to run on a local institutional network or a cloud-hosted Windows Server, utilizing IIS for robust process management.

---

## 🔄 Application Flow

### 📌 Flowchart

```mermaid
flowchart TD
    A[Start: Student Entrance] --> B{ID Card Scanned?}
    B -- Yes --> C[Fetch student details from DB]
    C --> D{Student Found?}
    D -- No --> E[Display Error: Invalid ID]
    D -- Yes --> F[Log Late Entry + Timestamp]
    F --> G[Display Student Profile + Stats]
    G --> H[Timeout: Reset Scanner UI]
    H --> B

    I[Staff Access] --> J[Login Portal]
    J --> K{Authenticate}
    K -- Success --> L[Dashboard]
    L --> M[View Reports / Analytics]
    M --> N[Delete/Export Records]
```

---

## 🔁 Sequence Diagram

```mermaid
sequenceDiagram
    participant S as Student ID Card
    participant K as Kiosk (Browser)
    participant B as PHP Backend
    participant D as SQL Database

    Note over S, K: Barcode Scanner Input
    K->>B: POST /save_scan.php (reg_no)
    B->>D: SELECT student from Student_Master
    D-->>B: Student Record Found
    B->>D: INSERT INTO late_entry_monitor
    B->>D: SELECT Stats (Total/Monthly)
    D-->>B: Aggregated Counts
    B-->>K: JSON Success (Name, Dept, Stats)
    Note over K: Display Profile & Visual Feedback
```

---

## 🧩 Module Breakdown

### 🖥️ Kiosk Module (`index.php`)

- **Isolation Mode**: Full-screen scanning interface designed for unattended kiosks.
- **Hardware Optimized**: Event listeners capture barcode data and auto-submit.
- **Visual Statistics**: Displays a student's photo and their current month's late entry count to serve as a visual deterrent.

### 🔐 Auth Module (`login.php`, `db.php`)

- **RBAC**: Supports `admin` and `hod` roles.
- **Session Security**: Uses `session_name` and standard PHP session management to prevent unauthorized access.

### 📊 Admin/Reporting Module (`report.php`, `student_summary.php`)

- **Analytics Dashboard**: Rich UI with Chart.js showing daily, monthly, and department-wise trends.
- **Advanced Filtering**: Multi-criteria search (Date range, Class, Dept, etc.).
- **Data Governance**: Bulk delete and range-based data clearing for administrators.

---

## ✨ Features

- **🚀 Instant Recognition**: Sub-second student verification and logging.
- **📉 Real-time Analytics**: Live charts for trend analysis (Daily/Monthly/Department-wise).
- **🛡️ Secure Access Control**: Role-based access ensures data privacy for departments.
- **📄 Professional Export**: One-click Excel/CSV export for all filtered data.
- **📅 Range Deletion**: Securely clear outdated records (Admin only).
- **📱 Responsive Design**: Optimized for both kiosk monitors and tablets.
- **👤 Profile Integration**: Automated photo loading based on Register Number.

---

## 🧰 Tech Stack (Detailed)

| Technology        | Purpose            | How it's used in this project                                                |
| :---------------- | :----------------- | :--------------------------------------------------------------------------- |
| **PHP 8.x**       | Backend Logic      | Handles AJAX requests, session management, and DB CRUD operations.           |
| **MS SQL Server** | Database           | Stores student masters and millions of late entry logs with indexed queries. |
| **Bootstrap 5**   | Frontend Styling   | Provides a premium, responsive UI with modern components.                    |
| **Chart.js**      | Data Visualization | Renders the Analytics Dashboard with 5+ types of charts.                     |
| **DataTables**    | Grid Management    | Provides fast sorting, pagination, and client-side searching for reports.    |
| **SweetAlert2**   | User Experience    | Replaces standard browser alerts with professional, animated dialogs.        |
| **IIS**           | Web Server         | Production-grade hosting on Windows Server with handled `web.config`.        |

---

## 📂 Project Structure

```bash
Late_Monitor_NCT/
├── index.php               # Student Scanner (Kiosk UI)
├── login.php               # Staff/Admin Login Portal
├── logout.php              # Session cleanup
├── report.php              # Analytics & Detailed Logs (Admin/HOD)
├── student_summary.php     # Aggregated Student Reports
├── db.php                  # Database Connection (PDO) & Auth Utilities
├── save_scan.php           # Post-scan Logic (The Engine)
├── delete_handler.php      # Record deletion management
├── get_classes.php         # Dependent dropdown API
├── chart_data.php          # Backend provider for Chart.js
├── footer.php              # Component-based UI footer
├── web.config              # IIS Server configuration
├── assets/
│   ├── images/
│   │   ├── nct.png         # Institution Logo
│   │   └── students/       # Student Photo Directory (<reg_no>.jpg)
│   └── (css/js)            # (Loaded via CDN for performance)
└── db.php.example          # Template for environment setup
```

---

## ⚙️ Installation & Setup

### 🖥️ System Requirements

- OS: Windows Server 2016+ / Windows 10/11
- Web Server: IIS 10.0+ OR XAMPP (Apache)
- PHP: 8.1 or higher
- Database: Microsoft SQL Server (Express/Standard/Enterprise)

### 🔧 Step-by-Step Setup

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/rajkumar-tech-2002/late_monitor_nct.git
   ```

2. **Database Configuration**:
   - Open SQL Server Management Studio (SSMS).
   - Create a database named `SLM_NCT`.
   - Execute the schema SQL to create `Student_Master`, `student_late_entry_monitor`, and `users` tables.

3. **Environment Secrets**:
   - Copy `db.php.example` to `db.php`.
   - Update `$serverName`, `$username`, and `$password` with your SQL credentials.

4. **IIS Implementation**:
   - Add a "New Website" in IIS.
   - Set the physical path to the project folder.
   - Install **PHP Manager for IIS** and choose PHP 8.x.
   - Ensure `extension=php_pdo_sqlsrv_8x_nts.dll` is enabled in `php.ini`.

5. **Permissions**:
   - Grant `Modify` access to the `assets/images/students` folder for the user `IIS_IUSRS`.

### ▶️ Run Commands

- **Development**: Access via `http://localhost/`
- **Production**: Access via institutional static IP (e.g., `http://10.11.16.xxx/`)

---

## 🔐 Security & Restrictions

- **Parameterized Queries**: 100% protection against SQL Injection via PHP PDO.
- **Session Isolation**: Authenticated users can only see relevant data (HODs restricted to their departments).
- **Input Sanitization**: All scanner and filter inputs are trimmed and cleaned before processing.
- **Scanner Integrity**: The `index.php` utilizes a "Read-only" input technique to prevent manual keyboard entry, ensuring data comes only from specialized hardware.

---

## 📡 API Design

### POST `/save_scan.php`

Used by the Kiosk to record a scan.

- **Request**: `reg_no` (string)
- **Response**:

```json
{
  "status": "success",
  "name": "JOHN DOE",
  "total_late_days": 12,
  "month_late_count": 3
}
```

---

## 🗄️ Database Design

### 📊 ER Diagram

```mermaid
erDiagram
    STUDENT_MASTER ||--o{ LATE_ENTRY_MONITOR : has
    USERS ||--o{ LATE_ENTRY_MONITOR : manages
    STUDENT_MASTER {
        string Reg_Number PK
        string Name
        string Department
        string Class
        string Gender
    }
    LATE_ENTRY_MONITOR {
        int id PK
        string reg_no FK
        string student_name
        date scan_date
        time entry_time
    }
    USERS {
        int id PK
        string username
        string password
        string role
    }
```

---

## 🚀 DevOps & Deployment

### ⚙️ Deployment Diagram

```mermaid
graph TD
    Dev[Developer Workstation] -->|Push| GitHub[GitHub Repo]
    GitHub -->|Manual/Auto Pull| WebServer[Windows Server - IIS]
    WebServer -->|Logs| AppLogs[IIS Logs]
    WebServer --- SQLServer[Remote MS SQL Instance]
```

---

## 📈 Scalability & Performance

- **Indexing**: Database columns `reg_no` and `scan_date` are indexed for high-performance reporting.
- **Server-side Fetching**: Large datasets are handled efficiently (Planned: DataTables Server-Side Processing).
- **Asset Optimization**: High-res student images are served as compressed JPEGs to reduce bandwidth.

---

## 🧹 Project Optimization सुझाव (Improvements)

### 🗑️ Suggested Removal

- **Thumbs.db**: Windows system cache file in `assets/images/`. (Remove via Git)
- **db.php**: Should be added to `.gitignore`. Use `.env` or `db.php.example` only.

### 🛠️ Code Improvements

1. **Modularization**: Break `report.php` into smaller components (e.g., `components/analytics.php`, `components/filter_bar.php`).
2. **Server-Side DataTables**: Current implementation fetches all records at once. For >10,000 logs, this will lag. Switch to AJAX-based server-side processing.
3. **Password Hashing**: Currently, `login.php` uses plaintext comparison. Switch to `password_hash()` and `password_verify()`.
4. **Environment Variables**: Use `phpdotenv` to keep credentials out of the codebase.

### 📐 Suggested Clean Structure

```text
project/
├── core/               # DB Connection, Auth Helpers
├── handlers/           # save_scan.php, delete_handler.php
├── components/         # Shared header/footer/sidebars
├── public/             # index.php, assets/ (Root)
└── views/              # report.php, student_summary.php
```

---

## 📸 Screenshots

_(Add high-resolution screenshots of the Scanner Dashboard and Admin Analytics here)_

---

## 🤝 Contribution Guide

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<p align="center">
  Built with ❤️ for <strong>Nandha College of Technology</strong> by <strong>Rajkumar Anbazhagan</strong>
</p>
