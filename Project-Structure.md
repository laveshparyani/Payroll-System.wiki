# Project Structure

The project is a flat set of PHP pages backed by a few shared connection scripts.

## Authentication
| File | Purpose |
|------|---------|
| `index.php` | Login page (entry point) |
| `login.php` | Processes the login form |
| `signup.php` | Registration page and handler |
| `forgot_password.php` | Password recovery page |

## Dashboard
| File | Purpose |
|------|---------|
| `home.php` | Main dashboard after login |
| `navbar.php` | Shared navigation bar (loads DataTables) |
| `settings.php`, `payment.php` | Additional pages |

## Company
| File | Purpose |
|------|---------|
| `company.php` | List and manage companies |
| `company_data_entry.php` | Add-company form |
| `company_connection.php` | Company queries |
| `edit_company.php` | Edit a company |
| `delete_company.php` | Delete a company |

## Employee
| File | Purpose |
|------|---------|
| `employee.php` | List and manage employees |
| `employee_data_entry.php` | Add-employee form |
| `employee_connection.php` | Employee queries |
| `process_add_employee.php` | Insert handler |
| `process_edit_employee.php` | Update handler |
| `edit_employee.php` | Edit an employee |
| `delete_employee.php` | Delete an employee |

## Designation
| File | Purpose |
|------|---------|
| `designation_details.php` | Pay-grade view per company |

## Shared / assets
| Path | Purpose |
|------|---------|
| `connection.php` | Core database connection |
| `css/style.css` | Stylesheet |
| `asset/` | Images and icons |
| `database/payroll.sql` | Database schema |
