<div align="center">

<!-- BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:16213e,100:0f3460&height=200&section=header&text=Rent%20A%20Car%20Automation&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Python%20%7C%20Tkinter%20%7C%20MySQL&descAlignY=58&descSize=18&descColor=90caf9" alt="banner"/>

<br/>

<!-- BADGES -->
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-FF6F00?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2ecc71?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

<br/>

> **A fully-featured desktop Car Rental Management System** built with Python, Tkinter GUI, and MySQL — supporting customer registration, vehicle management, rental processing, and live lease tracking from a single application.

<br/>

[Features](#-features) • [Screenshots](#-screenshots) • [Database Schema](#-database-schema) • [Installation](#-installation) • [Usage](#-usage) • [Tech Stack](#-tech-stack)

</div>

---

## 📌 Table of Contents

- [Mission](#-mission)
- [Features](#-features)
- [Screenshots & Wireframes](#-screenshots--wireframes)
- [Application Flow](#-application-flow)
- [Database Schema](#database-schema)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Future Enhancements](#-future-enhancements)
- [License](#-license)

---

## 🎯 Mission

Develop a robust desktop application for a **car rental system** using:

- 🐍 **Python** — core application logic
- 🖼️ **Tkinter** — graphical user interface
- 🗄️ **MySQL** — persistent relational database

The application launches with a **main screen containing 4 navigation buttons**, each opening a dedicated management window.

---

## ✨ Features

<div align="center">

| # | Module | Description |
|---|--------|-------------|
| 1 | 👤 **Customer Management** | Register and store full customer profiles |
| 2 | 🚗 **Vehicle Management** | Add and track entire vehicle fleet details |
| 3 | 📋 **Rental Processing** | Link customers to vehicles, set duration & destination |
| 4 | 📊 **Active Lease Viewer** | Live list of all currently rented vehicles |

</div>

---

### 👤 1. Customer Information Module

Register customers with complete personal details stored directly to MySQL.

| Field | Field | Field |
|-------|-------|-------|
| First Name | Surname | National ID |
| Date of Birth | Address | Telephone |
| Mobile Phone | Profession | Driving Licence Class |
| Marital Status | Education Status | — |

---

### 🚗 2. Vehicle Information Module

Manage the full vehicle fleet with detailed specifications and rental status.

| Field | Field | Field |
|-------|-------|-------|
| Vehicle Type | Make | Model |
| Year of Production | Fuel Type | Gear Type |
| Engine Power | Chassis Type | Engine Volume |
| Traction | Door Count | Colour |
| Engine No. | Chassis No. | Daily Rental Price |
| Rental Status | Out of Use | — |

---

### 📋 3. Rental Processing Module

The rental screen **dynamically maps** existing customer and vehicle records:

```
┌─────────────────────────────────────────────────────┐
│              RENTAL PROCESSING SCREEN               │
├──────────────────────┬──────────────────────────────┤
│  Select Customer     │  Select Vehicle               │
│  (from DB dropdown)  │  (from DB dropdown)           │
├──────────────────────┴──────────────────────────────┤
│  Rental Duration (days)  │  Journey Destination      │
├─────────────────────────────────────────────────────┤
│  ✅ Auto-mapped customer + vehicle data saved to DB  │
└─────────────────────────────────────────────────────┘
```

- Customers and vehicles are **selected from dropdowns** populated from the database
- All mapped data is written to the `rentals` table with a **timestamp**
- Calculates **total rental cost** automatically from daily price × days

---

### 📊 4. Active Lease Listing Module

Displays a live table of all vehicles currently on lease:

```
┌──────────┬────────────┬──────────┬───────────┬────────────┬──────────┐
│ Rental ID│ Customer   │ Vehicle  │ Start Date│ Duration   │ Dest.    │
├──────────┼────────────┼──────────┼───────────┼────────────┼──────────┤
│ 001      │ John Doe   │ Toyota   │ 2024-01-10│ 5 days     │ Ankara   │
│ 002      │ Jane Smith │ BMW X5   │ 2024-01-12│ 3 days     │ Istanbul │
└──────────┴────────────┴──────────┴───────────┴────────────┴──────────┘
```

---

## 📸 Screenshots & Wireframes

> The following wireframes illustrate the design layout of each screen.

### 🏠 Main Screen
```
┌──────────────────────────────────────────┐
│                                          │
│         🚗 RENT A CAR AUTOMATION         │
│                                          │
│   ┌──────────┐      ┌──────────────┐     │
│   │  Customer │      │   Vehicle    │     │
│   │   Info   │      │    Info      │     │
│   └──────────┘      └──────────────┘     │
│                                          │
│   ┌──────────┐      ┌──────────────┐     │
│   │  Rental  │      │  List Active │     │
│   │ Process  │      │   Rentals    │     │
│   └──────────┘      └──────────────┘     │
│                                          │
└──────────────────────────────────────────┘
```

### 👤 Customer Entry Screen
```
┌──────────────────────────────────────────┐
│         CUSTOMER INFORMATION             │
├──────────────────────────────────────────┤
│ Name:       [__________]                 │
│ Surname:    [__________]                 │
│ ID No:      [__________]                 │
│ Birth Date: [__________]                 │
│ Address:    [____________________]       │
│ Phone:      [__________]                 │
│ Mobile:     [__________]                 │
│ Profession: [__________]                 │
│ Licence:    [__________]                 │
│ Marital:    ( ) Single  ( ) Married      │
│ Education:  [Dropdown ▼]                 │
│                                          │
│         [ SAVE ]   [ CLEAR ]             │
└──────────────────────────────────────────┘
```

### 🚗 Vehicle Entry Screen
```
┌──────────────────────────────────────────┐
│          VEHICLE INFORMATION             │
├──────────────────────────────────────────┤
│ Type:       [Dropdown ▼]                 │
│ Make:       [__________]                 │
│ Model:      [__________]                 │
│ Year:       [__________]                 │
│ Fuel Type:  [Dropdown ▼]                 │
│ Gear:       [Dropdown ▼]                 │
│ Engine Pwr: [__________]                 │
│ Colour:     [__________]                 │
│ Daily Price:[__________]                 │
│ Status:     ( ) Available ( ) Rented     │
│             ( ) Out of Use               │
│                                          │
│         [ SAVE ]   [ CLEAR ]             │
└──────────────────────────────────────────┘
```

### 📋 Rental Processing Screen
```
┌──────────────────────────────────────────┐
│         RENTAL PROCESSING                │
├──────────────────────────────────────────┤
│ Customer:   [Select Customer ▼]          │
│ Vehicle:    [Select Vehicle  ▼]          │
│ Days:       [__________]                 │
│ Destination:[__________]                 │
│ Start Date: [__________]                 │
│                                          │
│ Total Cost: [ Auto-calculated ]          │
│                                          │
│         [ CONFIRM RENTAL ]               │
└──────────────────────────────────────────┘
```

---

## 🔄 Application Flow

```
                    ┌─────────────────┐
                    │   MAIN SCREEN   │
                    │  (4 Buttons)    │
                    └────────┬────────┘
          ┌─────────┬────────┴────────┬─────────┐
          ▼         ▼                 ▼         ▼
   ┌──────────┐ ┌──────────┐  ┌──────────┐ ┌──────────┐
   │ Customer │ │ Vehicle  │  │  Rental  │ │  Active  │
   │   Form   │ │   Form   │  │ Process  │ │ Listings │
   └────┬─────┘ └────┬─────┘  └────┬─────┘ └────┬─────┘
        │            │             │             │
        ▼            ▼             ▼             ▼
   ┌──────────┐ ┌──────────┐  ┌──────────┐ ┌──────────┐
   │customers │ │ vehicles │  │ rentals  │ │  Query   │
   │  table   │ │  table   │  │  table   │ │  JOIN    │
   └──────────┘ └──────────┘  └──────────┘ └──────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │     Maps customer + vehicle  │
                    │     data → rentals table     │
                    └─────────────────────────────┘
```

---

## 🗄️ Database Schema

### `customers` Table
```sql
CREATE TABLE customers (
    customer_id     INT AUTO_INCREMENT PRIMARY KEY,
    name            VARCHAR(50)  NOT NULL,
    surname         VARCHAR(50)  NOT NULL,
    national_id     VARCHAR(20)  UNIQUE NOT NULL,
    date_of_birth   DATE,
    address         TEXT,
    telephone       VARCHAR(20),
    mobile          VARCHAR(20),
    profession      VARCHAR(100),
    licence_class   VARCHAR(10),
    marital_status  VARCHAR(20),
    education       VARCHAR(50),
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### `vehicles` Table
```sql
CREATE TABLE vehicles (
    vehicle_id      INT AUTO_INCREMENT PRIMARY KEY,
    vehicle_type    VARCHAR(50),
    make            VARCHAR(50),
    model           VARCHAR(50),
    year            YEAR,
    fuel_type       VARCHAR(30),
    gear_type       VARCHAR(30),
    engine_power    VARCHAR(20),
    chassis_type    VARCHAR(30),
    engine_volume   VARCHAR(20),
    traction        VARCHAR(20),
    doors           INT,
    colour          VARCHAR(30),
    engine_no       VARCHAR(50) UNIQUE,
    chassis_no      VARCHAR(50) UNIQUE,
    daily_price     DECIMAL(10,2),
    is_rented       BOOLEAN DEFAULT FALSE,
    out_of_use      BOOLEAN DEFAULT FALSE
);
```

### `rentals` Table
```sql
CREATE TABLE rentals (
    rental_id       INT AUTO_INCREMENT PRIMARY KEY,
    customer_id     INT,
    vehicle_id      INT,
    rental_days     INT,
    destination     VARCHAR(100),
    start_date      DATE,
    total_cost      DECIMAL(10,2),
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (vehicle_id)  REFERENCES vehicles(vehicle_id)
);
```

---

## 🛠️ Tech Stack

<div align="center">

| Technology | Version | Role |
|------------|---------|------|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) **Python** | 3.x | Core application language |
| ![Tkinter](https://img.shields.io/badge/Tkinter-FF6F00?style=flat-square&logo=python&logoColor=white) **Tkinter** | Built-in | Desktop GUI framework |
| ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) **MySQL** | 8.x | Relational database |
| **mysql-connector-python** | Latest | Python ↔ MySQL bridge |

</div>

---

## ⚙️ Installation

### Prerequisites

- Python 3.x installed → [python.org](https://python.org)
- MySQL Server installed → [mysql.com](https://mysql.com)
- `pip` package manager

### Step-by-Step Setup

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/rent-a-car-automation.git
cd rent-a-car-automation
```

**2. Install dependencies**
```bash
pip install mysql-connector-python
```

**3. Set up the database**
```bash
mysql -u root -p
```
```sql
CREATE DATABASE rent_a_car;
USE rent_a_car;
SOURCE database/schema.sql;
```

**4. Configure database connection**

Edit `config.py` (or the connection block in `main.py`):
```python
DB_CONFIG = {
    "host":     "localhost",
    "user":     "root",
    "password": "your_password",
    "database": "rent_a_car"
}
```

**5. Launch the application**
```bash
python main.py
```

---

## 🚀 Usage

| Step | Action |
|------|--------|
| 1 | Launch `main.py` — the main 4-button screen appears |
| 2 | Click **Customer Info** → fill form → Save to DB |
| 3 | Click **Vehicle Info** → fill form → Save to DB |
| 4 | Click **Rental Process** → select customer & vehicle from dropdowns → set days & destination → Confirm |
| 5 | Click **Active Rentals** → view live table of all current leases |

---

## 📁 Project Structure

```
rent-a-car-automation/
│
├── main.py                  # Entry point — main screen with 4 buttons
├── config.py                # DB connection configuration
│
├── screens/
│   ├── customer_screen.py   # Customer information form
│   ├── vehicle_screen.py    # Vehicle information form
│   ├── rental_screen.py     # Rental processing screen
│   └── listing_screen.py    # Active lease listing screen
│
├── database/
│   ├── schema.sql           # Table creation scripts
│   └── db_helper.py         # DB connection & query helpers
│
├── assets/
│   └── icons/               # UI icons and images
│
└── README.md
```

---

## 🔮 Future Enhancements

- [ ] 🔐 Login & authentication system (admin / staff roles)
- [ ] 📄 PDF invoice generation per rental
- [ ] 📅 Due-date alerts for vehicle returns
- [ ] 📊 Dashboard with rental analytics & charts
- [ ] 🔍 Advanced search & filter on all listing screens
- [ ] 💾 Export data to Excel / CSV
- [ ] 🌙 Dark mode UI theme

---

## 👨‍💻 Author

<div align="center">

Built with dedication as part of a software development project.

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR_USERNAME)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_PROFILE)

</div>

---

## 📜 License

```
MIT License — free to use, modify, and distribute with attribution.
```

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f3460,50:16213e,100:1a1a2e&height=120&section=footer" alt="footer"/>

⭐ **If you found this project useful, please give it a star!** ⭐

</div>
