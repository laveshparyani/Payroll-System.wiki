# Database Schema

The application uses a MySQL database named `Payroll` with four tables. The full script is in [`database/payroll.sql`](https://github.com/laveshparyani/Payroll-System/blob/main/database/payroll.sql).

## Tables

### `admin`
Application users who can log in.

| Column | Type | Notes |
|--------|------|-------|
| `id` | INT, auto increment | Primary key |
| `name` | VARCHAR(100) | Full name |
| `mail_id` | VARCHAR(150) | Email address |
| `username` | VARCHAR(100) | Login username |
| `password` | VARCHAR(255) | Login password |

### `company`
Companies that employ staff.

| Column | Type | Notes |
|--------|------|-------|
| `company_id` | INT | Primary key (entered by the user) |
| `company_name` | VARCHAR(150) | |
| `company_address` | VARCHAR(255) | |
| `company_mail` | VARCHAR(150) | |

### `employee`
Employees, each linked to a company.

| Column | Type | Notes |
|--------|------|-------|
| `emp_id` | INT | Primary key |
| `emp_name` | VARCHAR(150) | |
| `emp_contact` | VARCHAR(20) | |
| `emp_address` | VARCHAR(255) | |
| `emp_salary` | DECIMAL(12,2) | |
| `company_id` | INT | Foreign key to `company` |

### `designation`
Pay grades defined per company.

| Column | Type | Notes |
|--------|------|-------|
| `designation_id` | INT | Primary key |
| `designation_name` | VARCHAR(150) | |
| `per_hour_salary` | DECIMAL(12,2) | |
| `per_month_salary` | DECIMAL(12,2) | |
| `per_hour_ot_salary` | DECIMAL(12,2) | Overtime, hourly |
| `per_month_ot_salary` | DECIMAL(12,2) | Overtime, monthly |
| `company_id` | INT | Foreign key to `company` |

## Relationships

- A **company** has many **employees** (`employee.company_id` references `company.company_id`).
- A **company** has many **designations** (`designation.company_id` references `company.company_id`).
