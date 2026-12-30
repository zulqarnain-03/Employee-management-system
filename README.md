# Employee Management System

A web-based Employee Management System built with **Laravel** that helps organizations manage employee records in one place. Admins can add, view, update, and delete employee information through a clean and responsive dashboard, making day-to-day HR record management fast and organized.

## Features

- Secure admin authentication
- Dashboard with employee overview
- Add new employees with complete details
- View employee list with search and pagination
- Update employee information
- Delete employee records
- Manage employee details such as name, email, phone, department, designation, and salary
- Responsive design built with Tailwind CSS
- Form validation with clear error messages

## Tech Stack

- **Backend:** Laravel (PHP)
- **Frontend:** Blade, Tailwind CSS, Vite
- **Database:** MySQL
- **Tools:** Composer, npm

## Installation

Clone the repository:

```bash
git clone https://github.com/zulqarnain-03/Employee-management-system.git
cd Employee-management-system
```

Install PHP dependencies:

```bash
composer install
```

Install frontend dependencies:

```bash
npm install
```

Create the environment file:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

Configure your database settings in the `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=employee_management
DB_USERNAME=root
DB_PASSWORD=
```

Run database migrations:

```bash
php artisan migrate
```

Build frontend assets:

```bash
npm run build
```

Start the development server:

```bash
php artisan serve
```

Open the application in your browser:

```
http://127.0.0.1:8000
```

## Usage

1. Register or log in as an admin.
2. Go to the dashboard to see the employee overview.
3. Use **Add Employee** to create a new employee record.
4. Edit or delete employee records from the employee list as needed.

## Project Structure

```
app/            Application logic (controllers, models)
database/       Migrations and seeders
public/         Public assets
resources/      Blade views, CSS, and JavaScript
routes/         Web and API routes
```

## Contributing

Contributions are welcome. Please fork the repository, create a new branch for your feature or fix, and submit a pull request.

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).

## Author

**Zulqurnain Abbasi**
- GitHub: [@zulqarnain-03](https://github.com/zulqarnain-03)
