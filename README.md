# Order Management System

## Problem

Order processing can leave product stock and order status in separate records. This coursework app brings the catalog, customer profiles, and order lifecycle into one Flask application backed by MySQL.

[YouTube demo](https://youtu.be/TemlVesiu04) · [Project documentation](Documentation/IM_FP_DOCUMENTATION.pdf) · [Database schema](database/schema.sql)

## Features

- **Customers** can register, edit their profile, add products to a session cart, check out, and view their order history.
- **Administrators** can manage products and product images, maintain customer records, and move orders through preparation, delivery, and completion.
- **Order checkout** creates order line items and deducts quantities from stock. The application uses role-specific dashboards and Flask-Login sessions.

## Stack

Python, Flask, Flask-Login, Jinja templates with Bootstrap, and MySQL via PyMySQL and SQLAlchemy. Flask-Migrate and the models share one SQLAlchemy instance. See the [app and routes](source_code/app.py) and the [entity-relationship diagram](Documentation/erd.jpg).

## Clean Setup Guide

1. Set up the Python environment from the repository root. The example uses PowerShell.

   ```powershell
   git clone https://github.com/renzkie8/order-management-system.git
   cd order-management-system
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

2. Start MySQL and create a new, empty database named `cccs105` for the demo. The local MySQL user in `DATABASE_URL` needs permission to create and use tables in this database.
3. Copy the environment template and edit the resulting `source_code/.env`. Set `DATABASE_URL`, choose a random `SECRET_KEY`, and set a local `ADMIN_PASSWORD`.

   ```powershell
   Copy-Item source_code/.env.example source_code/.env
   ```

4. Initialize the disposable database. The initializer drops and recreates the app tables and seeds the `admin` account with `ADMIN_PASSWORD`.

   ```powershell
   cd source_code
   ..\.venv\Scripts\python.exe init_db.py
   ..\.venv\Scripts\python.exe -m flask run
   ```

5. Open [the local app](http://127.0.0.1:5000/) and sign in as `admin` with the password from `.env`.

## Coursework, Credits & Validation

Bacsain, Colico, and Tercero submitted this Group 5 project for CCCS 105 (Information Management System 1), BSCS 2-A. The portfolio copy came from `G5_BACSAIN_COLICO_TERCERO_FP_IM_CCCS_105.zip` and excludes account records, password hashes, private environment settings, and bundled virtual environments. See the [portfolio audit](VALIDATION.md), [file inventory](FILES.md), and [data and publishing notes](DATA.md). Original notices apply to collaborative work and third-party assets.
