# 🏨 Hotel Booking Service

## Project Description
**Hotel Booking Service** is a modern web application for booking hotels, villas, and cottages. Users can browse available properties, select dates, view photos, and book accommodations online. The administrator manages properties, bookings, and users.  

The project is developed using **Node.js (Express/TypeScript)** for the backend and **React / Next.js + MUI or Tailwind** for the frontend.  

Goal: create a **production-ready project** covering all lab work requirements (structure, testing, CI/CD, performance, modularity).

---

## 🎯 Main Features

### User:
- Registration and login.
- Browse available properties (filter by type, price, location).
- View detailed property information (photos, description, reviews).
- Book properties for selected dates.
- View own booking history.

### Administrator:
- Manage properties (add, edit, delete).
- Manage user bookings.
- View statistics (number of bookings, popular properties).

---

## 🛠 Technology Stack

| Part | Technologies |
|------|--------------|
| **Backend** | Node.js, Express, TypeScript, MongoDB / PostgreSQL, Mongoose / Prisma |
| **Frontend** | React / Next.js, MUI / TailwindCSS, React Router / Next.js Routing |
| **Authentication** | JWT / Cookie-based Auth |
| **Testing** | Jest, Supertest (unit & integration), Cypress / Playwright (e2e) |
| **CI/CD** | GitHub Actions, deployment on Render / Vercel |
| **Linting / Code Style** | ESLint, Prettier, Husky git-hooks, commitlint |
| **Performance** | Lighthouse, k6 / Artillery, Clinic.js |

---
## 📝 User Roles

| Role | Access |
|------|--------|
| **User** | Browse properties, make bookings, view booking history |
| **Administrator** | Manage properties and bookings, view statistics |
---

## 🎨 UX/UI

- Focus on a modern interface with smooth animations and responsive design.
- Users see a homepage with popular properties.
- Separate admin panel for administrators.

