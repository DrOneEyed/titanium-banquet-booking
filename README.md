# Titanium Banquet Booking System

A full-featured PHP web application for managing bookings at a banquet hall and event venue. Covers the complete customer journey from browsing to booking and payment tracking, with a dedicated admin portal.

## Features

- **Guest Portal** — Browse available services, view pricing, and submit bookings
- **Booking Management** — Real-time booking history and status tracking
- **Authentication** — Secure login, registration, and password recovery
- **Admin Dashboard** — View, approve, and manage all reservations
- **Email Notifications** — Automated booking confirmations via PHP mailer
- **Service Catalogue** — Detailed service pages with images and descriptions

## Pages

| Page | Description |
|------|-------------|
| `index.php` | Homepage with service overview |
| `book-services.php` | Service selection and booking form |
| `booking-history.php` | Customer booking history |
| `login.php` / `logout.php` | Authentication |
| `forgot-password.php` / `change-password.php` | Password management |
| `about.php` | About the venue |
| `mail.php` | Email notification handler |
| `admin/` | Admin management panel |

## Tech Stack

![PHP](https://img.shields.io/badge/PHP-7.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Getting Started

```bash
git clone https://github.com/DrOneEyed/titanium-banquet-booking.git
cd titanium-banquet-booking
```

1. Import the schema from `SQL File/` into MySQL
2. Update `includes/dbconnection.php` with your credentials
3. Run with Apache/XAMPP or PHP built-in server:

```bash
php -S localhost:8000 obbs/index.php
```

## License

MIT