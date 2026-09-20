# Getting Started

This guide walks you through running the Payroll System on your own machine.

## Prerequisites

- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP + MySQL stack such as WAMP or MAMP)
- A web browser
- Git (optional, for cloning)

## Steps

1. **Get the code into your web root.**
   For XAMPP, that is the `htdocs` folder:
   ```bash
   git clone https://github.com/laveshparyani/Payroll-System.git
   ```
   (Or download the ZIP and extract it into `htdocs`.)

2. **Create the database.**
   - Start **Apache** and **MySQL** in the XAMPP control panel.
   - Open phpMyAdmin at `http://localhost/phpmyadmin`.
   - Import [`database/payroll.sql`](https://github.com/laveshparyani/Payroll-System/blob/main/database/payroll.sql). It creates the `Payroll` database and all four tables.

3. **Check the connection settings.**
   Open `connection.php` and confirm the values match your local MySQL:
   | Setting | Default |
   |---------|---------|
   | Host | `localhost` |
   | User | `root` |
   | Password | *(empty)* |
   | Database | `Payroll` |

4. **Open the app.**
   Visit `http://localhost/Payroll-System/index.php`.

5. **Create an admin account.**
   Use the **Sign Up** link to register, then log in.

## Troubleshooting

| Problem | Likely cause / fix |
|---------|--------------------|
| "Connection failed" | MySQL is not running, or credentials in `connection.php` do not match |
| Blank page | Check that the `Payroll` database and its tables exist |
| Login always fails | Make sure you signed up first; the `admin` table must have a row |
