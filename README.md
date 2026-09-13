# Reliable and Customized Store - E-commerce Website

A complete, production-ready e-commerce platform for custom orders and manual payments.

## Features

✅ **User Features:**
- User registration and login
- Browse and search products
- Shopping cart functionality
- Secure checkout process
- Order tracking and history
- Profile management
- Payment screenshot upload (Easypaisa/JazzCash)

✅ **Admin Features:**
- Admin dashboard with statistics
- Manage products (CRUD operations)
- Manage orders (Approve/Reject/Update status)
- Manage users
- View payment screenshots
- Order management system

✅ **Security:**
- CSRF protection
- Input sanitization and validation
- Secure file uploads
- SQL injection prevention
- Session management
- Password hashing

✅ **Design:**
- Fully responsive (mobile, tablet, desktop)
- Modern, clean UI
- Smooth user experience

## Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache web server with mod_rewrite enabled

### Setup Steps

1. **Clone/Download the project**
   ```bash
   cd /path/to/your/webserver
   git clone [repository-url] reliablecustomizedstore
   ```
   Note: The folder name can be anything. The site name is configured in `config/config.php`.

2. **Configure Database**
   - Create a MySQL database:
     ```sql
     CREATE DATABASE reliablecustomizedstore CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
     ```
     Note: You can use any database name. Update `DB_NAME` in `config/config.php` accordingly.
   - Import the database schema:
     ```bash
     mysql -u root -p reliablecustomizedstore < database.sql
     ```

3. **Configure Application**
   - Edit `config/config.php`:
     ```php
     define('DB_HOST', 'localhost');
     define('DB_USER', 'your_db_user');
     define('DB_PASS', 'your_db_password');
     define('DB_NAME', 'reliablecustomizedstore'); // Update with your database name
     define('SITE_URL', 'http://localhost/reliablecustomizedstore'); // Update with your actual URL
     ```

4. **Set Permissions**
   ```bash
   chmod 755 uploads/
   chmod 755 uploads/payments/
   ```

5. **Default Super Admin Credentials**
   - Email: `admin@racs.online`
   - Password: `admin123`
   - Role: `super_admin` (can promote users to admin)
   - **⚠️ IMPORTANT: Change this password immediately after first login!**
   
   **If login fails**, run the password reset script:
   - Visit: `http://localhost/apnasalestore/reset-admin-password.php?reset=admin123`
   - **DELETE the reset-admin-password.php file after use for security!**

## Project Structure

```
reliablecustomizedstore/
├── admin/              # Admin panel pages
│   ├── dashboard.php
│   ├── orders.php
│   ├── products.php
│   └── users.php
├── assets/             # Static assets
│   └── css/
│       └── style.css
├── auth/               # Authentication pages
│   ├── login.php
│   ├── register.php
│   └── logout.php
├── config/             # Configuration files
│   ├── config.php
│   ├── database.php
│   └── functions.php
├── includes/           # Reusable components
│   ├── header.php
│   └── footer.php
├── images/             # Product images and media
├── uploads/            # Uploaded files
│   └── payments/       # Payment screenshots
├── user/               # User dashboard pages
│   └── dashboard.php
├── index.php           # Homepage
├── shop.php            # Product listing
├── product.php         # Product details
├── cart.php            # Shopping cart
├── checkout.php        # Checkout page
├── order-confirmation.php
├── about.php
├── contact.php
├── faq.php
├── feedback.php
├── privacy.php
├── terms.php
├── database.sql        # Database schema
└── .htaccess          # Apache configuration
```

## Usage

### For Customers:
1. Register an account or login
2. Browse products on the shop page
3. Add products to cart
4. Proceed to checkout
5. Upload payment screenshot (Easypaisa/JazzCash)
6. Track orders in dashboard

### For Admins:
1. Login with admin credentials
2. Access admin dashboard
3. Manage products, orders, and users
4. Approve/reject orders after verifying payments
5. Update order statuses

## Payment Setup

Update payment account numbers in `config/config.php`:
```php
define('EASYPAISA_ACCOUNT', '03323544343');
define('JAZZCASH_ACCOUNT', '03323544343');
```

## Security Notes

- Change default admin password
- Update database credentials
- Ensure uploads directory has proper permissions
- Use HTTPS in production
- Regularly backup database
- Keep PHP and MySQL updated

## Support

For issues or questions:
- Email: Aqib@racs.online
- Phone: 0315-4881588

## License

This project is proprietary software.

## Credits

Developed for Reliable and Customized Store (RACS)

