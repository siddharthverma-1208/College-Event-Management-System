# EventHub — Campus Event Management & Registration Platform

A responsive, modern campus event discovery and student registration web platform engineered with **React 18, TypeScript, Tailwind CSS, Vite, and RESTful API Architecture**.

---

## 📌 Architectural Overview
- **Event Discovery & Filtering:** Interactive catalog supporting dynamic category filtering, search querying, and real-time seat availability tracking.
- **Student Registration Engine:** Comprehensive registration workflow with client-side field validation, academic roll-number verification, and duplicate-entry prevention.
- **Administrative Command Center:** Protected operations desk displaying aggregate registration metrics, participant rosters, search filters, and one-click CSV export for reporting.
- **Responsive UI & Theming:** Custom dark/light mode toggle with smooth transitions built using Tailwind CSS utility classes and reusable atomic UI components.
- **Backend API Layer:** Modular PHP/MySQL REST service endpoints managing event persistence, attendee registration records, and report generation.

---

## 🛠️ Tech Stack
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons
- **State Management:** React Context API & Local Persistence
- **Backend Services:** PHP (REST API Endpoints), Apache/Nginx
- **Database:** MySQL (Relational Schema)

---

## 🗄️ Relational Database Schema
The database architecture (`backend/sql/database.sql`) comprises:
- `events`: Event metadata, dates, venue, capacity, and registration status.
- `students`: Student profile records (Name, Email, Roll Number, Branch, Year).
- `registrations`: Normalized mapping table linking students with registered events.
- `admin_users`: Administrative operator credentials.

---

## ⚡ Quickstart

### 1. Frontend Setup
```bash
# Install dependencies
npm install

# Launch development server
npm run dev