# ☕ Kape Inato — Café Ordering & Admin System

A full-stack web app for **Kape Inato**, a family-run kapehan in Tagbilaran, Bohol. Customers browse the menu and order ahead for pickup; the café owner manages the menu, inventory, orders, payments, and feedback from a protected admin dashboard.

Built with **PHP, MySQL, vanilla JavaScript, and CSS**, and designed to run on free shared hosting ([InfinityFree](https://www.infinityfree.com/)).

---

## ✨ Features

### Customer side
- **Landing page** (`index.php`) with the café's story, highlights, and call-to-action.
- **Live menu** (`menu.php`) pulled from the database, grouped by category (Pizza, Pasta, Drinks, Appetizers), with "special" items highlighted.
- **Ratings & reviews**: customers can leave feedback per menu item, and average ratings are shown on the menu.
- **Online pre-ordering** (`order.php`):
  - Cart with live stock validation (out-of-stock or unavailable items can't be ordered)
  - Pickup time and special instructions
  - **Email confirmation** sent via PHPMailer (Gmail SMTP)
  - **GCash / Maya payment proof upload** with an in-page QR code for payment
  - **Order lookup** by order ID + email, plus a printable receipt with a QR code

### Admin side
- **Secure login** (`login.php`): bcrypt password hashing, session ID regeneration, timing-attack mitigation.
- **Dashboard** (`admin.php`) with revenue, today's sales, order counts, and charts (Chart.js).
- **Menu management**: add / edit / delete items, image upload with MIME-type and size validation, category default images.
- **Inventory tab**: quick stock edits, availability toggles, and a bulk stock reset.
- **Online order management**: status workflow `pending → confirmed → preparing → ready → completed` (or `cancelled`), payment proof review, and payment confirmation. Customers are emailed on status changes.
- **Real-time notifications** (`notifications.php`): the dashboard polls for new orders and new payment proofs and shows toast alerts, with an adaptive polling interval to go easy on shared hosting.
- **Feedback viewer** and **analytics** tabs.
- **Action log** (`action_logs.txt`) recording admin activity.
- **Data reset tool** (`reset.php`, auth-guarded) for wiping test orders, order items, feedback, and logs while keeping menu items.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8+ (MySQLi, prepared statements) |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3 (custom dark theme), vanilla JavaScript |
| Email | [PHPMailer](https://github.com/PHPMailer/PHPMailer) over Gmail SMTP |
| Charts | [Chart.js](https://www.chartjs.org/) |
| QR codes | [qrcodejs](https://github.com/davidshimjs/qrcodejs) (generation), [html5-qrcode](https://github.com/mebjas/html5-qrcode) (scanning) |
| Hosting | InfinityFree (shared hosting) |

---

## 📁 Project Structure

```
/                         <- one level ABOVE the public web root
├── config.php            # DB + SMTP credentials (NOT committed)
└── htdocs/               # public web root
    ├── index.php         # Landing page
    ├── menu.php          # Public menu + customer feedback
    ├── order.php         # Online ordering, payment proof, order lookup
    ├── login.php         # Admin login
    ├── admin.php         # Admin dashboard (menu, orders, inventory, feedback, analytics, logs)
    ├── notifications.php # JSON endpoint polled by the admin dashboard
    ├── reset.php         # Auth-guarded test-data wipe
    ├── db.php            # MySQLi connection (loads ../config.php)
    ├── helpers.php       # Shared helpers (image fallbacks, safe DB error logging)
    ├── script.js         # QR generate / scan logic
    ├── style.css         # Site-wide styles
    ├── src/              # PHPMailer v7.0.2 (bundled; order.php loads Exception, PHPMailer, SMTP)
    └── uploads/          # Menu images
        └── payment_proofs/   # Customer payment screenshots
```

> `config.php` lives **outside** `htdocs` on purpose, so it can never be served to the browser.

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Create the database
Create a MySQL database and the tables below (this schema is reconstructed from the queries in the code; adjust types as needed):

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL            -- bcrypt hash
);

CREATE TABLE menu_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  description TEXT,
  category ENUM('Pizza','Pasta','Drinks','Appetizers') NOT NULL DEFAULT 'Pizza',
  price DECIMAL(10,2) NOT NULL,
  is_special TINYINT(1) NOT NULL DEFAULT 0,
  image_path VARCHAR(255) DEFAULT 'default.jpg',
  stock_quantity INT NOT NULL DEFAULT 100,
  is_available TINYINT(1) NOT NULL DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE online_orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  customer_name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  phone VARCHAR(30),
  total_amount DECIMAL(10,2) NOT NULL,
  pickup_time DATETIME NULL,
  special_instructions TEXT,
  status ENUM('pending','confirmed','preparing','ready','completed','cancelled') DEFAULT 'pending',
  payment_status VARCHAR(30) DEFAULT 'unpaid',   -- unpaid | proof_submitted | confirmed
  payment_method VARCHAR(20),                    -- GCash | Maya
  payment_proof VARCHAR(255),
  payment_confirmed_at DATETIME NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE online_order_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  online_order_id INT NOT NULL,
  menu_item_id INT NOT NULL,
  quantity INT NOT NULL,
  price_at_time DECIMAL(10,2) NOT NULL,
  FOREIGN KEY (online_order_id) REFERENCES online_orders(id) ON DELETE CASCADE
);

CREATE TABLE feedback (
  id INT AUTO_INCREMENT PRIMARY KEY,
  menu_item_id INT NOT NULL,
  customer_name VARCHAR(100),
  rating TINYINT NOT NULL,
  comment TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Create your admin account
Generate a bcrypt hash and insert it:
```php
<?php echo password_hash('your-strong-password', PASSWORD_BCRYPT);
```
```sql
INSERT INTO users (username, password) VALUES ('admin', '<paste-hash-here>');
```

### 4. Configure credentials
Copy `config.sample.php` to `config.php`, place it **one level above** your web root, and fill in your values:

```php
define('DB_HOST', 'your-db-host');
define('DB_USER', 'your-db-user');
define('DB_PASS', 'your-db-password');
define('DB_NAME', 'your-db-name');

define('SMTP_HOST', 'smtp.gmail.com');
define('SMTP_PORT', 587);
define('SMTP_USER', 'yourgmail@gmail.com');
define('SMTP_PASS', 'your-16-char-app-password');   // https://myaccount.google.com/apppasswords
define('SMTP_FROM_NAME', 'Kape Inato');
```

Can't place a file above `htdocs`? `db.php` falls back to environment variables set in `.htaccess` (`SetEnv DB_HOST ...`). If you go that route, make sure `.htaccess` is **not** committed.

### 5. PHPMailer (already included)
[PHPMailer](https://github.com/PHPMailer/PHPMailer) v7.0.2 is bundled in `htdocs/src/`, so there is nothing to install. `order.php` only loads `Exception.php`, `PHPMailer.php`, and `SMTP.php`. The other files in that folder (`OAuth.php`, `POP3.php`, etc.) are unused, but harmless to keep.

If `src/PHPMailer.php` is ever missing, ordering still works. Only email confirmations are disabled.

### 6. Folder permissions
Make sure `uploads/` and `uploads/payment_proofs/` exist and are writable (`755`), and that the app can write `action_logs.txt`.

### 7. Deploy
Upload the contents of `htdocs/` to your host's public web root, then visit:
- `/` — public site
- `/login.php` — admin login

---

## 🔒 Security Notes

- All database access uses **prepared statements**; output is escaped with `htmlspecialchars()`.
- Passwords use **bcrypt** (`password_verify`); the old MD5 fallback was removed.
- Session ID is regenerated on login to prevent session fixation.
- Uploads are validated by **real MIME type** (via `finfo`) and size, and renamed with unique IDs.
- Raw DB errors are logged server-side and never shown to visitors.
- Credentials live outside the web root and are **gitignored**.

**Known areas to improve** (good first issues!):
- Several admin actions (status changes, deletes, resets) run on `GET` requests. Moving them to `POST` with **CSRF tokens** would prevent forged-link attacks.
- `reset.php` and the factory reset are destructive. Consider a confirmation step or disabling them in production.
- `script.js` posts to `qr-tool.php`, which is not included in this repo. Add it or remove that flow.

---

## 🗺️ Roadmap Ideas
- CSRF protection and `POST`-only admin actions
- Move inline CSS/JS in `order.php` and `admin.php` into separate files
- Customer accounts and order history
- Online payment gateway integration
- Unit/integration tests and a `schema.sql` migration file

---

## 👥 Credits

Email sending powered by [PHPMailer](https://github.com/PHPMailer/PHPMailer), licensed under LGPL 2.1 (license headers are kept in the source files in `src/`).

Built for **Kape Inato** (*Kape En Ato*), Tagbilaran City, Bohol, Philippines. ☕

## 📄 License

Choose a license (e.g. [MIT](https://choosealicense.com/licenses/mit/)) and add a `LICENSE` file before publishing.
