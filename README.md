# Barangay Incident Log and Information System

A web-based incident management system designed to help barangay administrators record, monitor, manage, and generate reports of community incidents. The system provides separate interfaces for administrators and residents, streamlining incident submission, resolution tracking, and record archiving.

Developed as a small capstone project for **Bachelor of Science in Information Technology (BSIT) – 2nd Year** at the **National College of Science and Technology (NCST)**.

## Project Information

| Detail | Description |
|---|---|
| Project Name | Barangay Incident Log and Information System |
| Project Type | Web-Based Information System |
| Development Start | October 2024 |
| Completion Date | December 2024 |
| Development Period | October – December 2024 |
| Academic Level | 2nd Year BSIT |
| Institution | National College of Science and Technology |

## Features

### User Module
- Submit incident reports through an online reporting form.
- Access the user dashboard.
- View and track submitted incident reports.
- Receive form validation and submission feedback.

### Administrator Module
- Access a dedicated administrator dashboard.
- Monitor submitted and pending incident reports.
- Review and manage incident records.
- Record incident resolutions and corresponding details.
- Automatically archive resolved incident reports.
- View and manage archived incident records.

### Reporting and System Features
- Generate PDF reports using FPDF.
- Generate reports for incident logs, resolved incidents, and archived records.
- Display welcome messages through Bootstrap modals.
- Implement form validation and user feedback.
- Provide modular headers based on user roles and page types.
- Support separate authentication and registration processes for administrators and users.

## Technologies Used

| Technology | Purpose |
|---|---|
| PHP 7+ | Backend development and server-side processing |
| MySQL | Database management |
| phpMyAdmin | Database administration |
| Bootstrap 5 | Responsive user interface and components |
| HTML5 / CSS3 | Web structure and styling |
| JavaScript | Client-side functionality and interactivity |
| AJAX | Asynchronous requests and data processing |
| Font Awesome | Icons and visual elements |
| DataTables | Interactive data tables |
| FPDF | PDF report generation |

## Project Structure

```text
Barangay-Incident-Log/
│
├── admin_archive_log.php
├── admin_dashboard.php
├── admin_incident_log.php
├── admin_log.php
├── admin_resolve_log.php
│
├── brgy_san_francisco.sql
├── index.php
├── user_dashboard.php
├── user_log.php
├── user_report.php
│
├── css/
├── js/
├── images/
├── includes/
│   ├── headers/
│   ├── admin_config.php
│   ├── admin_log_form.php
│   ├── admin_register.php
│   ├── admin_resolve_form.php
│   ├── user_config.php
│   ├── user_report_form.php
│   └── ...
│
├── fpdf/
├── reports_pdf/
│
├── Group Photos/
└── FINAL PAPER.pdf
```

## Installation and Setup

The project runs locally using **XAMPP**.

### Prerequisites

Make sure the following are installed:

- [XAMPP](https://www.apachefriends.org/) – Apache and MySQL services
- A modern web browser
- Git (optional, for cloning the repository)

### 1. Clone the Repository

Open your terminal and navigate to your XAMPP `htdocs` directory.

```bash
cd C:/xampp/htdocs
```

Clone the repository:

```bash
git clone https://github.com/your-username/Barangay-Incident-Log.git
```

Alternatively, download the repository as a ZIP file and extract it into the `htdocs` directory.

### 2. Start XAMPP Services

Open the XAMPP Control Panel and start:

- Apache
- MySQL

### 3. Import the Database

1. Open [phpMyAdmin](http://localhost/phpmyadmin/).
2. Create a new database named `brgy_san_francisco`.
3. Select the newly created database.
4. Navigate to the **Import** tab.
5. Upload the `brgy_san_francisco.sql` file located in the project root directory.
6. Click **Import** or **Go** to execute the SQL file.

### 4. Configure the Database Connection

Check the database configuration files under the `includes/` directory.

Make sure the database connection settings match your local XAMPP configuration:

```php
$host = "localhost";
$username = "root";
$password = "";
$database = "brgy_san_francisco";
```

*Note: The configuration above assumes the default XAMPP MySQL credentials. Adjust the values if your local setup uses different credentials.*

### 5. Run the Application

Open your preferred web browser and visit:

```text
http://localhost/Barangay-Incident-Log/
```

The system should now be accessible through your local development environment.

## Project Documentation

The repository includes the original academic documentation:

- `FINAL PAPER.pdf` – Project documentation and capstone paper.
- `Group Photos/` – Project-related documentation and group photos.

## Development Timeline

| Milestone | Date |
|---|---|
| Development Started | October 2024 |
| Project Completed | December 2024 |

## Author

**Ychicko Legaspi**

Bachelor of Science in Information Technology (BSIT)  
National College of Science and Technology (NCST)

*Developed as an academic capstone project.*

## License

This repository is currently unlicensed and intended for academic purposes.

All rights reserved by the author. No permission is granted for redistribution, modification, or commercial use without prior authorization.

---

*Developed from October to December 2024.*
