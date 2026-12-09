<p align="center">
  <img src="img/banner.svg" alt="MediConnect banner" width="100%">
</p>

# MediConnect System

A web-based healthcare management system that connects **patients**, **doctors** and **administrators** on a single platform. Built with PHP, MySQL, HTML and CSS.

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Installation](#installation)
5. [Screenshots](#screenshots)
6. [User Manual](#user-manual)
   - [Getting Started](#getting-started)
   - [Patient Guide](#patient-guide)
   - [Doctor Guide](#doctor-guide)
   - [Admin Guide](#admin-guide)
7. [Troubleshooting](#troubleshooting)
8. [Documentation](#documentation)
9. [Author](#author)

---

## Features

- Role-based access: **Admin**, **Doctor**, **Patient**
- Secure sign-up, login and logout with sessions
- Separate dashboard for each role
- Centralized MySQL database (`medi1.sql`)
- Simple, responsive interface

## Tech Stack

| Layer     | Technology            |
| --------- | --------------------- |
| Frontend  | HTML, CSS             |
| Backend   | PHP                   |
| Database  | MySQL / MariaDB       |
| Server    | Apache (XAMPP/WAMP)   |

## Project Structure

```
mediconnect-system/
├── admin/                  # Admin dashboard and pages
├── doctor/                 # Doctor dashboard and pages
├── patient/                # Patient dashboard and pages
├── css/                    # Stylesheets
├── img/                    # Images and assets
│   ├── banner.svg
│   └── screenshots/        # App screenshots used in this README
├── connection.php          # Database connection
├── create-account.php      # Account creation
├── signup.php              # Registration handler
├── login.php               # Login handler
├── logout.php              # Logout handler
├── index.html              # Landing page
├── medi1.sql               # Database schema and sample data
└── MediConnect-System.pdf  # Project documentation
```

## Installation

### Requirements

- [XAMPP](https://www.apachefriends.org/) (or WAMP/LAMP) with PHP 7.4+ and MySQL
- A modern web browser (Chrome, Firefox, Edge)

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/mostasim1157/mediconnect-system.git
   ```

2. **Move the project** into your server's web root:

   - XAMPP: `C:\xampp\htdocs\mediconnect-system`
   - Linux: `/var/www/html/mediconnect-system`

3. **Start Apache and MySQL** from the XAMPP Control Panel.

4. **Create the database**

   - Open `http://localhost/phpmyadmin`
   - Create a new database (use the name that `medi1.sql` expects, e.g. `medi1`)
   - Click **Import** and select `medi1.sql`

5. **Configure the connection**

   Open `connection.php` and make sure the credentials match your setup:

   ```php
   $database = new mysqli("localhost", "root", "", "medi1");
   ```

6. **Run the app**

   Visit `http://localhost/mediconnect-system/` in your browser.

---

## Screenshots

| Home Page | Login |
| :---: | :---: |
| ![Home](img/screenshots/home.png) | ![Login](img/screenshots/login.png) |

| Patient Dashboard | Doctor Dashboard | Admin Dashboard |
| :---: | :---: | :---: |
| ![Patient](img/screenshots/patient-dashboard.png) | ![Doctor](img/screenshots/doctor-dashboard.png) | ![Admin](img/screenshots/admin-dashboard.png) |

---

## User Manual

### Getting Started

1. Open the home page (`index.html`).
2. **New user?** Click **Sign Up** / **Create Account**, fill in your details and submit.
3. **Existing user?** Click **Login**, enter your email and password.
4. After login, you are redirected to the dashboard for your role (Patient, Doctor or Admin).
5. To leave safely, always click **Logout**.

![Sign up](img/screenshots/signup.png)

> **Tip:** Never share your password. Log out when using a shared computer.

---

### Patient Guide

After logging in as a patient you can:

| Task                    | How                                                                 |
| ----------------------- | ------------------------------------------------------------------- |
| View dashboard          | Home screen after login shows your overview                         |
| Find a doctor           | Browse the doctor list and view their details                       |
| Book an appointment     | Choose a doctor, pick a date/time, confirm the booking              |
| Manage appointments     | Open **My Appointments** to view or cancel bookings                 |
| Update profile/settings | Open **Settings** to edit your information or password              |

![Patient dashboard](img/screenshots/patient-dashboard.png)

**Booking an appointment (step by step)**

1. Log in as a patient.
2. Open the doctors / sessions page.
3. Select a doctor and an available slot.
4. Confirm the booking and note your appointment details.

---

### Doctor Guide

After logging in as a doctor you can:

![Doctor dashboard](img/screenshots/doctor-dashboard.png)

| Task                  | How                                                      |
| --------------------- | -------------------------------------------------------- |
| View dashboard        | See your upcoming appointments and summary               |
| Manage schedule       | Add or remove available sessions/time slots              |
| View appointments     | See which patients booked with you                       |
| View patients         | Access the list of patients who booked your sessions     |
| Update profile        | Edit your information or password in **Settings**        |

---

### Admin Guide

After logging in as an administrator you can:

![Admin dashboard](img/screenshots/admin-dashboard.png)

| Task                 | How                                                          |
| -------------------- | ------------------------------------------------------------ |
| View dashboard       | System-wide overview (users, doctors, appointments)          |
| Manage doctors       | Add, edit or remove doctor accounts                          |
| Manage patients      | View and manage registered patients                          |
| Manage schedules     | Oversee sessions and appointments across the system          |

> **Security:** Change the default admin password immediately after the first login.

---

## Troubleshooting

| Problem                                   | Solution                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------- |
| `Connection failed` / blank page          | Check MySQL is running and `connection.php` credentials are correct       |
| Database not found                        | Import `medi1.sql` and confirm the database name matches `connection.php` |
| Page shows PHP code instead of the site   | Open via `http://localhost/...`, not by double-clicking the file          |
| Login not working                         | Make sure you registered first, and check email/password spelling         |
| 404 Not Found                             | Confirm the folder is inside `htdocs` and named `mediconnect-system`      |

## Documentation

Full project report: [`MediConnect-System.pdf`](MediConnect-System.pdf)

## Author

**Md. Mostasim Billah**
GitHub: [@mostasim1157](https://github.com/mostasim1157)

---

*Developed for educational purposes.*
