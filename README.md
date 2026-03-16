# Landlord-Tenant Management System

A comprehensive, mobile-first web application for managing properties, tenants, and payments.

## Features

- **Dashboard**: Real-time overview of revenue, tenants, and properties.
- **Property Management**: Add and list properties.
- **Tenant Management**: Register and manage tenants, track lease details.
- **Rent Tracking**: Record payments, view history, and generate receipts.
- **Water Bill Management**: Track and bill water usage.
- **WhatsApp Integration**: Send payment receipts and reminders via WhatsApp (requires Twilio).
- **Responsive Design**: Optimized for both desktop and mobile devices.
- **Dark Mode**: Built-in dark/light theme toggle.

## Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui
- **Backend**: Next.js API Routes, Prisma ORM
- **Database**: SQLite (Development)
- **Authentication**: NextAuth.js

## Getting Started

### Prerequisites

- Node.js (v18+)
- npm

### Installation

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    cd landlord-system
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Set up environment variables:
    Create a `.env` file in the root directory (or use the existing one) and add the following:

    ```env
    DATABASE_URL="file:./dev.db"
    NEXTAUTH_SECRET="your-secret-key"
    NEXTAUTH_URL="http://localhost:3000"
    
    # Optional: Twilio for WhatsApp
    TWILIO_ACCOUNT_SID="your-sid"
    TWILIO_AUTH_TOKEN="your-token"
    TWILIO_WHATSAPP_NUMBER="whatsapp:+14155238886"
    ```

4.  Initialize the database:
    ```bash
    npx prisma db push
    ```

5.  (Optional) Seed the database:
    *Note: The automatic seed script might encounter issues. You can manually add data using Prisma Studio.*
    ```bash
    npx prisma studio
    ```

6.  Run the development server:
    ```bash
    npm run dev
    ```

7.  Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

- `src/app`: Application routes and pages.
- `src/components`: Reusable UI components.
- `src/lib`: Utility functions, database connection, authentication config.
- `prisma`: Database schema and migrations.

## License

MIT
