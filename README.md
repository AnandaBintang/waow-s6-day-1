# WAOW Season 6 - Flask Workshop
## RESTful API, CRUD Operations & Frontend Integration

![Flask](https://img.shields.io/badge/Flask-3.0.0-blue)
![Python](https://img.shields.io/badge/Python-3.8+-green)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple)

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)

---

## Overview

This is a complete Flask-based web application with RESTful API for managing customers, products, and transactions. Built for **WAOW (Wonderful Adventure of Website) Season 6** workshop by CODER Telkom University Surabaya.

### What You'll Learn:
- Building RESTful APIs with Flask
- CRUD operations with MySQL database
- Frontend-backend integration using Fetch API
- Modern web design with Bootstrap 5

---

## Features

- ✅ **Customer Management** - Add, edit, delete, and view customer data
- ✅ **Product Management** - Manage product inventory with categories
- ✅ **Transaction History** - View transactions and customer statistics
- ✅ **RESTful API** - Complete CRUD endpoints for all entities
- ✅ **Responsive Design** - Mobile-friendly interface
- ✅ **Real-time Updates** - Dynamic data loading with Fetch API

---

## Prerequisites

Before starting, make sure you have:

- **Python 3.8+** installed ([Download](https://www.python.org/downloads/))
- **MySQL 8.0+** installed ([Download](https://dev.mysql.com/downloads/mysql/))
- **Text Editor** (VS Code recommended)
- **Web Browser** (Chrome, Firefox, or Safari)

---

## Installation

### Step 1: Clone or Download Project

```bash
# If using Git
git clone <repository-url>
cd waow-workshop

# Or download and extract the ZIP file
```

### Step 2: Create Virtual Environment

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Database Setup

### Step 1: Create Database

Open MySQL and create the database:

```sql
CREATE DATABASE shop;
USE shop;
```

### Step 2: Import Database Schema

Import the provided `Shop.sql` file:

**Method 1 - MySQL Command Line:**
```bash
mysql -u root -p shop < Shop.sql
```

**Method 2 - MySQL Workbench:**
1. Open MySQL Workbench
2. Connect to your MySQL server
3. Go to: Server → Data Import
4. Select `Shop.sql` file
5. Click "Start Import"

### Step 3: Configure Database Connection

Edit the `.env` file with your MySQL credentials:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=shop
```

**Important:** Replace `your_mysql_password` with your actual MySQL password!

---

## Running the Application

### Step 1: Activate Virtual Environment

Make sure your virtual environment is activated (you should see `(venv)` in your terminal).

### Step 2: Start Flask Server

**macOS/Linux:**
```bash
python3 app.py
```

**Windows:**
```bash
python app.py
```

### Step 3: Open in Browser

Navigate to: **http://127.0.0.1:5000**

You should see the landing page! 🎉

---

## API Endpoints

### Customers API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/customers/` | Get all customers |
| GET | `/api/customers/<id>` | Get single customer |
| POST | `/api/customers/` | Create new customer |
| PUT | `/api/customers/<id>` | Update customer |
| DELETE | `/api/customers/<id>` | Delete customer |
| GET | `/api/customers/stats` | Get customer statistics |

### Products API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products/` | Get all products |
| GET | `/api/products/<id>` | Get single product |
| POST | `/api/products/` | Create new product |
| PUT | `/api/products/<id>` | Update product |
| DELETE | `/api/products/<id>` | Delete product |
| GET | `/api/products/categories` | Get all categories |
| GET | `/api/products/low-stock` | Get low stock products |

### Transactions API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/transactions/` | Get all transactions |
| GET | `/api/transactions/<id>` | Get transaction details |
| GET | `/api/transactions/customer/<id>` | Get customer transactions |
| GET | `/api/transactions/stats` | Get transaction statistics |
| GET | `/api/transactions/recent` | Get recent transactions |
| GET | `/api/transactions/top-customers` | Get top customers |

---

## Project Structure

```
waow-workshop/
├── app.py                    # Main Flask application
├── requirements.txt          # Python dependencies
├── .env                      # Environment variables
├── Shop.sql                  # Database schema & data
├── README.md                 # This file
│
├── config/
│   └── database.py          # Database configuration
│
├── routes/
│   ├── customers.py         # Customer API routes
│   ├── products.py          # Product API routes
│   └── transactions.py      # Transaction API routes
│
├── templates/
│   ├── index.html           # Landing page
│   ├── customers.html       # Customers management
│   ├── products.html        # Products management
│   └── transactions.html    # Transactions view
│
└── static/
    ├── css/
    │   └── style.css        # Custom styles
    └── js/
        ├── main.js          # Main JavaScript
        ├── customers.js     # Customers functionality
        ├── products.js      # Products functionality
        └── transactions.js  # Transactions functionality
```

---

##  Troubleshooting

### Problem: "Module not found"
**Solution:**
```bash
pip install -r requirements.txt
```

### Problem: "Can't connect to MySQL"
**Solution:**
1. Check MySQL is running
2. Verify credentials in `.env` file
3. Test connection: `mysql -u root -p`

### Problem: "CORS error in browser"
**Solution:**
- Make sure `flask-cors` is installed
- Check `CORS(app)` is in `app.py`

### Problem: "Port 5000 already in use"
**Solution:**
Change port in `app.py`:
```python
app.run(debug=True, port=5001)
```

### Problem: "Database not found"
**Solution:**
```sql
CREATE DATABASE shop;
```
Then import `Shop.sql` again.

---

## Testing with Postman

1. Download Postman: https://www.postman.com/downloads/
2. Import the API endpoints
3. Test each endpoint:
   - GET http://127.0.0.1:5000/api/customers/
   - POST http://127.0.0.1:5000/api/customers/
   - etc.

---

## Credits

**Workshop:** WAOW (Wonderful Adventure of Website) Season 6  
**Organizer:** CODER Telkom University Surabaya  
**Date:** November 15-16, 2025

---

## License

This project is for educational purposes as part of WAOW Season 6 workshop.

---

## You're Ready!

Start the workshop and happy coding! Have Fun :D !

Made by: Adzanil R


