# Zenvvy - Restaurant Management System 🍽️

**Zenvvy** is a comprehensive, full-stack Restaurant Management System built as a desktop application using **Next.js**, **React**, **Electron**, and **Prisma**. It provides an all-in-one solution for managing a restaurant's day-to-day operations seamlessly.

---

### **Special Acknowledgment**
> This project was specially developed for **PM Shri Government Senior Secondary School, Bhillowal Pacca, Amritsar** as part of an initiative to encourage technological literacy, digital empowerment, and real-world software engineering practices.

---

## 🌟 Key Features

- **Point of Sale (POS):** Fast and intuitive billing system for handling customer orders, bill printing, and checkout.
- **Table Management:** Visual representation of restaurant tables, showing real-time occupancy and order status.
- **Kitchen Display System (KDS):** Direct communication between the front-of-house and kitchen staff for streamlined order preparation.
- **Menu Management:** Dynamic addition, deletion, and pricing of food items across different categories.
- **Inventory Tracking:** Stock tracking, ingredient monitoring, and automated low-stock alerts.
- **Analytics & Reports:** Detailed insights into sales history, top-selling items, and revenue over time.
- **Customer Database:** Keep track of returning customers for personalized service.

## 🛠️ Technology Stack

- **Frontend:** Next.js (App Router), React 19, custom CSS components.
- **Backend/Database:** Prisma ORM with SQLite (local database for offline desktop capability).
- **Desktop Container:** Electron & Electron Builder for packaging the web app into native macOS and Windows applications.

## 🚀 Getting Started

Follow these instructions to run the application locally on your machine.

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm** or **yarn**

### Installation

1. **Clone the Repository**
   ```bash
   git clone <YOUR_GITHUB_REPO_URL>
   cd RM
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Database Setup**
   The application uses a local SQLite database via Prisma. Run the migrations to initialize the schema:
   ```bash
   npx prisma generate
   npx prisma db push
   ```

### Running the App

To start the application in development mode (spins up both the Next.js server and the Electron desktop window):

```bash
npm run app
```

Alternatively, to run just the web version:
```bash
npm run dev
```

### Building for Production

To package the application into a standalone native executable for your operating system:

**For macOS:**
```bash
npm run package-mac
```

**For Windows:**
```bash
npm run package-win
```

*The generated executables will be located in the `dist/` directory.*

---

**Restaurant Management System** — Empowering modern culinary businesses with robust software solutions.

