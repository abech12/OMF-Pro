# Oromia Microfinance Management System

A web-based Microfinance Management System designed to digitize and streamline microfinance operations, including member management, savings tracking, loan disbursement, and repayment schedules.

> **Project Status:** 🚧 Legacy Modernization & Active Refactoring
>
> The existing system was built using an earlier version of Laravel and Blade templates. It is undergoing modernization, with plans to upgrade to **Laravel 12** and integrate **React.js** for improved maintainability, performance, and user experience.

---

## 🛠 Tech Stack

### Current Foundation
- **Backend:** PHP / Laravel (Legacy Version)
- **Frontend:** Blade Templates, HTML5, CSS3, JavaScript
- **Database:** MySQL

### Planned Modernization
- **Backend:** Laravel 12
- **Frontend:** React.js
- **Architecture:** RESTful API or Inertia.js
- **Database:** MySQL
- **Authentication:** Laravel Sanctum / Breeze

---

## ✨ Core Modules

- **Member Management:** Customer registration, KYC records, and account profiles.
- **Savings Management:** Deposits, withdrawals, and balance tracking.
- **Loan Management:** Loan applications, approvals, interest calculations, and disbursements.
- **Repayment Management:** Installment schedules, payment records, and overdue tracking.
- **Dashboard & Reports:** Operational summaries, transaction history, and financial reports.

---

## 🗺 Modernization Roadmap

- [ ] **Phase 1: Backend Upgrade** – Upgrade to Laravel 12 and modernize database migrations and seeders.
- [ ] **Phase 2: API & Authentication** – Implement secure authentication, role-based access control, and backend endpoints.
- [ ] **Phase 3: React Integration** – Develop reusable React components, dashboards, and interactive interfaces.
- [ ] **Phase 4: Testing & Deployment** – Implement application testing, validate financial calculations, and prepare deployment.

---

## 🚀 Getting Started

### Current Legacy Version

**1. Clone the repository**

```bash
git clone https://github.com/abech12/oromia-microfinance-management-system.git
cd oromia-microfinance-management-system
```

**2. Install dependencies**

```bash
composer install
```

**3. Configure environment**

```bash
cp .env.example .env
php artisan key:generate
```

**4. Configure your MySQL database**

Update the database credentials in your `.env` file.

**5. Run migrations**

```bash
php artisan migrate
```

**6. Start the development server**

```bash
php artisan serve
```

---

## 👨‍💻 Developer

**Habtamu Wossen**

Full Stack Developer | PHP, Laravel & React

---

*This project is continuously evolving through modernization, refactoring, and new feature development.*
