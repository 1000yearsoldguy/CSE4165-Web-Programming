# CSE 4165 — Web Programming

Class notes, lab exercises, and assignments for **CSE 4165: Web Programming**. The repository progresses from static HTML/CSS layouts to client-side JavaScript, then to server-side PHP and MySQL CRUD exercises.

## Repository Structure

| Directory | Topics | Highlights |
| --- | --- | --- |
| [`1st class/`](./1st%20class) | HTML forms | Table-based form with text, email, radio, file inputs |
| [`2nd class/`](./2nd%20class) | HTML + CSS | Form styling, email pattern validation, button states |
| [`3rd class/`](./3rd%20class) | CSS box model | Div styling and button hover/focus rules |
| [`4th class/`](./4th%20class) | CSS layout & positioning | Centered login cards, background images, navigation bar |
| [`5th class/`](./5th%20class) | CSS Grid & Flexbox | Dashboard grid layout, split panels, Facebook-style login clone |
| [`6th class/`](./6th%20class) | Responsive UI | LinkedIn-style landing page with images and grid layout |
| [`7th class/`](./7th%20class) | JavaScript basics | DOM access, events, arithmetic calculator, all-operator calculator, Pineapple Punch bill calculator |
| [`8th class/`](./8th%20class) | PHP fundamentals | Variables, conditionals, loops, functions, form handling, PHP chessboard generator, PHP Pineapple Punch calculator |
| [`9th class/`](./9th%20class) | PHP + MySQL | `mysqli` connection, SELECT/UPDATE/DELETE queries, aggregate and conditional queries |

## Technologies Used

- **HTML5** — semantic structure, forms, tables
- **CSS3** — Flexbox, Grid, positioning, responsive layouts
- **JavaScript (ES6)** — DOM manipulation, events, form validation
- **PHP 8+** — server-side scripting, form processing, `mysqli`
- **MySQL** — database queries and updates via `mysqli`

No build tools, package managers, or external dependencies are required.

## Getting Started

### Static pages (Classes 1–7)

Open any `index.html` (or `1st class.html`, `2nd class.html`) directly in a browser. Most pages reference a sibling `style.css` or `script.js`, so keep the folder structure intact.

### PHP pages (Classes 8–9)

PHP files require a local PHP environment (e.g., XAMPP, Laragon) or the PHP built-in server:

```bash
php -S localhost:8000
```

Then browse to the relevant folder, for example:

- `http://localhost:8000/8th%20class/Chessboard/index.html`
- `http://localhost:8000/8th%20class/class%20work/index.html`
- `http://localhost:8000/9th%20class/mysql/index.php`

### Database setup (Class 9)

The MySQL exercises connect to:

```
Host:     localhost
User:     root
Password: (empty)
Database: uiuweb
Table:    student
```

Expected `student` columns, based on the queries: `sl`, `name`, `s_id`, `dept`, `mark`, `age`.

Create the database and table in phpMyAdmin or the MySQL CLI before running files in `9th class/`:

```sql
CREATE DATABASE uiuweb;
USE uiuweb;
CREATE TABLE student (
  sl INT,
  name VARCHAR(100),
  s_id VARCHAR(20),
  dept VARCHAR(50),
  mark INT,
  age INT
);
```

### 9th Class MySQL Exercises

| File | Purpose |
| --- | --- |
| `index.php` | Lists all students |
| `q1.php` | Lists students, updates `name` where `age > 50`, re-lists |
| `q2.php` | Lists students, updates `dept` where `mark < 33`, re-lists |
| `q3.php` | Lists students and computes average `mark` for ages 30–60 |
| `q4.php` | Retrieves `mark` of the oldest student |
| `q5.php` | Adds 2 marks to students over 50, subtracts 2 from students under 30 |
| `q6.php` | Deletes students with `mark` 30–50 and `age` 20–50 |

## Notes

- Several files are coursework snapshots and contain intentional simplifications (e.g., inline event handlers, commented-out experiments, hard-coded local database credentials for lab use). Do not reuse the database credentials in production.
- Images and assets are stored alongside the pages that use them.

## Course Information

- **Course:** CSE 4165 — Web Programming
- **Repository:** [1000yearsoldguy/CSE4165-Web-Programming](https://github.com/1000yearsoldguy/CSE4165-Web-Programming)
