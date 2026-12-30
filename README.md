# JewelFlow

JewelFlow is a jewelry retail and atelier management system built for stores that manage sales, inventory, gold pricing, customer relationships, purchasing, and in-house production in one place.

The repository contains a React administration frontend and a Laravel REST API backend.

## Features

- Point-of-sale workflow for jewelry sales and invoice generation
- Sales history, payment settlement, refunds, cancellations, and buybacks
- Product, category, metal, material, gemstone, and unit management
- Raw-material inventory and made-product/crafting order tracking
- Gold rate and live spot-price management
- Supplier and purchase-order management
- Customer profiles, promotions, and VIP membership tiers
- Store settings, users, roles, permissions, and activity logs
- Sales, buyback, inventory, cash-flow, and gold-rate reports

## Tech Stack

### Frontend

- React 19
- Vite
- Tailwind CSS
- React Router
- Axios
- i18next

### Backend

- PHP 8.2+
- Laravel 12
- Laravel Sanctum
- Spatie Laravel Permission
- MySQL or another Laravel-supported database
- Pest for tests

## Repository Structure

```text
JewelFlow/
├── admin-frontend/   # React and Vite administration interface
├── backend/          # Laravel REST API
├── gold_prices.php   # Standalone gold-price utility
└── gold_cache.json   # Cached gold-price data
```

## Getting Started

### Prerequisites

- PHP 8.2 or newer
- Composer
- Node.js 20 or newer
- npm
- A MySQL/MariaDB database

### Backend Setup

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Update the database settings in `backend/.env`, including `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD`, then create the database:

```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

The API will be available at `http://127.0.0.1:8000`. Laravel's API routes are served under `/api`.

### Frontend Setup

In a second terminal:

```bash
cd admin-frontend
npm install
npm run dev
```

The frontend is available at `http://localhost:5173` by default. It connects to `http://127.0.0.1:8000/api`; to use another API URL, create `admin-frontend/.env`:

```env
VITE_API_URL=http://127.0.0.1:8000/api
```

## Demo Accounts

The database seeders create role-specific accounts:

| Role | Email | Password |
| --- | --- | --- |
| Super Admin | `superadmin@gmail.com` | `SuperAdmin@123` |
| Admin | `admin@gmail.com` | `Admin@123` |
| Manager | `manager@gmail.com` | `Manager@123` |
| Cashier | `cashier@gmail.com` | `Cashier@123` |
| Goldsmith | `goldsmith@gmail.com` | `Goldsmith@123` |
| Accountant | `accountant@gmail.com` | `Accountant@123` |

Change these credentials before using the application outside a local development environment.

## API Development

Run the API test suite from the backend directory:

```bash
cd backend
php artisan test
```

Build the frontend with:

```bash
cd admin-frontend
npm run build
```
