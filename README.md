# Nebula Portal (TSM)

A full-stack **Task & Secure File Management** web application with **role-based access control (RBAC)**, manager signup approval, task/file review workflows, and MongoDB persistence.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [User Roles & Workflows](#user-roles--workflows)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [API Overview](#api-overview)
- [Database](#database)
- [Deployment Notes](#deployment-notes)

---

## Features

- **Role-Based Access Control (RBAC):** Separate capabilities for `admin`, `manager`, and `user` (employee) accounts.
- **Manager Approval Workflow:** Manager signups require explicit admin approval before they can log in.
- **Task Management:** Admins can create and assign tasks to individual users or all users with deadlines and descriptions; employees can track and mark tasks complete.
- **Manager Review System:** Managers can review completed tasks and employee-uploaded files—either approving them or reverting them with required feedback comments.
- **Secure File Management:** Upload, download, review, and password-protect files.
- **Dashboard & Analytics:** Role-aware overview cards, weekly task activity chart, user directory, and pending manager approvals.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Lucide Icons, Recharts, Axios, Sonner |
| **Backend** | Node.js, Express.js, MongoDB Driver, bcrypt, CORS, dotenv |
| **Database** | MongoDB (`nebula` database: `users`, `tasks`, `files` collections) |

---

## Project Structure

```text
nebula-portal-TSM-main/
├── backend/
│   ├── server.js          # Express server & REST API routes
│   ├── db.js              # MongoDB connection setup
│   ├── check-mongodb.js   # Database connectivity check script
│   ├── uploads/           # Uploaded file storage
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/      # Login, signup, and role selection
│   │   │   ├── dashboard/ # Stats, user list, PendingManagers, ManagerReview
│   │   │   ├── layout/    # Dashboard layout & navigation
│   │   │   ├── tasks/     # TaskForm, TaskItem, task lists
│   │   │   └── ui/        # Reusable Radix/Tailwind UI primitives
│   │   ├── pages/         # Index, Dashboard, TasksPage, SecureFilesPage, CompletedPage, NotFound
│   │   ├── utils/api.ts   # Centralized Axios client & API helpers
│   │   └── types.ts       # Shared TypeScript interfaces
│   ├── vite.config.ts     # Dev server (port 8080) & /api proxy to backend
│   └── package.json
└── README.md
```

---

## User Roles & Workflows

### Roles

| Role | Access & Responsibilities |
| :--- | :--- |
| **Admin** | Full access; approves or rejects pending manager signups; creates and assigns tasks; views all users, tasks, and files. |
| **Manager** | Requires admin approval (`isApproved: true`) before login; reviews completed tasks and employee-uploaded files; approves or reverts items with feedback. |
| **User (Employee)** | Immediate login after signup; views and completes assigned tasks; uploads secure files; views review statuses and manager feedback. |

### Key Workflows

1. **Manager Signup & Approval**
   - User signs up with the `manager` role (`isApproved: false`).
   - Login is blocked until an admin approves the request in the **Pending Manager Approvals** panel (`PUT /api/users/:id/approve` or `DELETE /api/users/:id/reject`).
2. **Task Review**
   - Admin assigns a task → Employee marks it `complete` → Task enters `pending_review` → Manager approves or reverts it to `incomplete` with a comment.
3. **File Review**
   - Employee uploads a file → File enters `pending_review` → Manager approves or reverts it with a comment.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/try/download/community) (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Backend Setup

1. Navigate to the backend directory and install dependencies:
   ```bash
   cd backend
   npm install
   ```
2. Create a `backend/.env` file:
   ```env
   MONGODB_URI=mongodb://localhost:27017/nebula
   PORT=5000
   ```
   *(Replace `MONGODB_URI` with your MongoDB Atlas connection string if using Atlas.)*
3. Start the backend server:
   ```bash
   npm run dev
   ```
   The API server runs on `http://localhost:5000`.

### Frontend Setup

1. Navigate to the frontend directory and install dependencies:
   ```bash
   cd frontend
   npm install
   ```
2. *(Optional)* Configure `frontend/.env` to point to a custom backend URL:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```
   If omitted, `frontend/src/utils/api.ts` falls back to `https://nebula-portal.onrender.com/api`.
3. Start the development server:
   ```bash
   npm run dev
   ```
   The frontend runs on `http://localhost:8080` and proxies `/api` and `/uploads` requests to `http://localhost:5000`.

---

## API Overview

| Resource | Endpoints |
| :--- | :--- |
| **Auth & Users** | `GET /api/users`, `GET /api/users/:id`, `POST /api/users`, `POST /api/login`, `PUT /api/users/:id/approve`, `DELETE /api/users/:id/reject`, `GET/POST /api/users/sso` |
| **Tasks** | `GET /api/tasks`, `GET /api/tasks/:id`, `POST /api/tasks`, `PUT /api/tasks/:id` |
| **Files** | `GET /api/files`, `GET /api/files/:id`, `POST /api/files`, `DELETE /api/files/:id`, `PUT /api/files/:id/review` |

---

## Database

You can inspect the `nebula` database using [MongoDB Compass](https://www.mongodb.com/products/compass):
- Connect to `mongodb://localhost:27017` (or your Atlas URI).
- Open the `nebula` database to view the `users`, `tasks`, and `files` collections.

---

## Deployment Notes

- **Frontend (Vercel):** Set `VITE_API_URL` in your Vercel project environment variables to your deployed backend `/api` URL.
- **Backend (Render / Node host):** Set `MONGODB_URI` and `PORT` in your host's environment variables.
- **File Storage Note:** In development/demo mode, some file previews/encryption behaviors are simulated client-side; production deployments should back file uploads with persistent object storage (e.g., S3 or MongoDB GridFS).
