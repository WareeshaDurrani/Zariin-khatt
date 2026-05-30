# Zariin-khatt
Zariin Khatt — Where Art Meets Soul

A full-stack PHP e-commerce web application for my Pakistani calligraphy and Islamic art studio, serving customers across Khyber Pakhtunkhwa (KPK).

About the Project
Zariin Khatt (meaning Golden Script) is an online storefront and order management platform for a calligraphy art studio based in Peshawar, KPK, Pakistan. Customers can browse original artworks, purchase pieces, submit custom artwork orders with their own designs, and track their orders — all in one place.
The platform is built from scratch using a lightweight custom MVC framework in PHP, with no heavy dependencies like Laravel or Symfony, keeping it fast and easy to deploy on shared hosting.

Features
Customer-Facing

Browse and search the artwork gallery (full-text search on title, description, and medium)
View detailed artwork pages with reviews and average ratings
Add items to a session-based cart and checkout
Upload payment proof (bank transfer / JazzCash / EasyPaisa) at checkout
Submit custom artwork orders — upload your own design file, specify canvas dimensions and thickness
Track order history and status from a personal account dashboard
Password reset via email
Newsletter subscription and unsubscribe
Contact form

Admin Panel

Dashboard with order/sales overview
Manage artworks (create, edit, delete) with image upload
Manage orders: view details, update status and estimated delivery, mark as shipped/delivered
Review and quote custom orders — send price quotes to customers via email
View all registered customers
View contact messages and mark as replied

Security & Reliability

CSRF protection on all forms
Input sanitization and server-side validation
Session-based authentication with role separation (customer / admin)
Password hashing with password_hash()
Secure file upload handling with type and size checks

Project Structure
zariin-khatt/
│
├── app/
│   ├── config/
│   │   ├── config.php          # Site constants, business info, payment details
│   │   ├── database.php        # PDO database connection
│   │   └── mail.php            # PHPMailer SMTP config
│   │
│   ├── controllers/
│   │   ├── HomeController.php
│   │   ├── ArtworkController.php
│   │   ├── GalleryController.php
│   │   ├── CartController.php
│   │   ├── CheckoutController.php
│   │   ├── AuthController.php
│   │   ├── AccountController.php
│   │   ├── CustomOrderController.php
│   │   ├── ReviewController.php
│   │   ├── SearchController.php
│   │   ├── ContactController.php
│   │   ├── PasswordResetController.php
│   │   └── admin/
│   │       ├── AdminAuthController.php
│   │       ├── DashboardController.php
│   │       ├── ArtworkAdminController.php
│   │       ├── OrderAdminController.php
│   │       └── CustomerAdminController.php
│   │
│   ├── core/
│   │   ├── Controller.php      # Base controller (view, redirect, json helpers)
│   │   ├── Database.php        # PDO wrapper with query/fetch helpers
│   │   ├── Model.php           # Base model
│   │   ├── Router.php          # Lightweight regex router with {param} placeholders
│   │   └── Session.php         # Session helper (get, set, flash, forget)
│   │
│   ├── helpers/
│   │   ├── auth.php            # isLoggedIn, requireAuth, requireAdmin, loginUser
│   │   ├── csrf.php            # CSRF token generation and verification
│   │   ├── format.php          # Price formatting, date helpers
│   │   ├── mailer.php          # sendMail() wrapper
│   │   ├── sanitize.php        # Input sanitization
│   │   ├── upload.php          # File upload handling
│   │   └── validation.php      # Fluent validator (required, numeric, inList, etc.)
│   │
│   ├── models/
│   │   ├── Artwork.php         # featured(), findBySlug(), search()
│   │   ├── Cart.php            # Session-based cart logic
│   │   ├── Category.php        # withCounts()
│   │   ├── ContactMessage.php
│   │   ├── CustomOrder.php
│   │   ├── Newsletter.php
│   │   ├── Order.php           # Order + order_items management
│   │   ├── Review.php          # forArtwork(), averageRating()
│   │   └── User.php            # findByEmail(), create(), password reset
│   │
│   └── views/
│       ├── layouts/
│       │   ├── header.php      # Main site header + nav
│       │   ├── footer.php      # Footer + newsletter signup
│       │   ├── admin-header.php
│       │   └── admin-footer.php
│       ├── pages/              # All customer-facing pages
│       ├── admin/              # Admin panel views
│       ├── emails/             # HTML email templates
│       └── partials/           # Reusable components (artwork card, flash messages)
│
├── database/
│   ├── schema.sql              # MySQL schema (run this first)
│   ├── schema-sqlite.sql       # SQLite schema for local dev
│   └── seed.sql                # Sample data for testing
│
├── docs/
│   ├── er-diagram.png          # Entity-Relationship diagram
│   ├── er-diagram.svg
│   ├── project-report.html
│   └── screenshots/            # App screenshots
│
├── public/
│   └── assets/
│       ├── images/             # Static UI images
│       └── uploads/
│           ├── gallery/        # Artwork images
│           └── custom-designs/ # Customer-uploaded design files
│
├── storage/                    # Writable storage (logs, etc.)
├── .env.example                # Environment variable template
├── .gitignore
└── README.md

Database Schema
The database (zariin_khatt) consists of 8 tables:
