# Dayflow — Intelligent Human Resource Management System

**Dayflow** is a full-stack Human Resource Management System (HRMS) designed to simplify and digitize everyday HR operations such as employee onboarding, attendance tracking, leave management, payroll, notifications, and profile management.

The application uses a **React + TypeScript frontend** and a **Node.js + Express backend**, with JWT-based authentication, bcrypt password hashing, and role-based access control.

> **Note:** Dayflow is currently a demonstration/prototype application. Employee data is stored in memory and is reset when the backend restarts.

---

## ✨ Features

### 🔐 Authentication & Authorization

* Employee registration and login
* Simulated email verification flow
* Secure password hashing using **bcrypt**
* JWT-based authentication
* Protected API routes
* Role-based access control
* Separate HR Admin, Manager, and Employee roles

### 👥 Employee Management

* Employee profiles
* Self-service profile editing
* Employee information management
* Role-based access to HR functionality

### ⏰ Attendance Management

* Employee check-in/check-out
* Attendance calendar
* Attendance percentage calculation
* Attendance history
* Real-time dashboard statistics

### 🌴 Leave Management

* Submit leave requests
* View leave balance
* HR/Admin leave approval and rejection
* Automatic leave balance updates
* Approved leave reflected in attendance
* Notifications for leave decisions

### 💰 Payroll

* Employee-specific payroll information
* Payslip breakdown
* Payroll data displayed through the employee dashboard

### 🔔 Notifications

* Notifications for important HR events
* Leave approval/rejection notifications
* Backend-generated notification updates

### 🤖 Dayflow AI Assistant

* Context-aware in-app assistant
* Answers questions using the signed-in employee's actual application data
* Can provide information such as:

  * Remaining leave balance
  * Attendance percentage
  * Employee-specific HR information

The assistant is intentionally deterministic and does **not** send personal HR data to an external AI service.

### 🎨 User Interface

* Responsive React interface
* Dark mode
* Dashboard-based navigation
* Role-specific UI
* Interactive charts and reports

---

## 🏗️ Tech Stack

### Frontend

| Technology   | Purpose               |
| ------------ | --------------------- |
| React        | User interface        |
| TypeScript   | Type-safe development |
| Vite         | Frontend build tool   |
| Recharts     | Data visualization    |
| Lucide React | UI icons              |
| CSS          | Styling               |

### Backend

| Technology | Purpose                    |
| ---------- | -------------------------- |
| Node.js    | Runtime                    |
| Express.js | REST API                   |
| JWT        | Authentication             |
| bcryptjs   | Password hashing           |
| dotenv     | Environment configuration  |
| CORS       | Cross-origin communication |

---

## 🏛️ Architecture

```text
                    ┌──────────────────────┐
                    │      React Client    │
                    │   TypeScript + Vite  │
                    └──────────┬───────────┘
                               │
                               │ REST API
                               ▼
                    ┌──────────────────────┐
                    │    Express Server    │
                    │      Node.js         │
                    └──────────┬───────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
        Authentication    HR Operations    Authorization
          JWT + bcrypt    Attendance       Role Checks
                          Leave
                          Payroll
                          Notifications
                               │
                               ▼
                    ┌──────────────────────┐
                    │   In-Memory Store    │
                    │      db.js           │
                    └──────────────────────┘
```

The frontend communicates with the backend through a centralized API layer in:

```text
client/src/api.ts
```

The backend separates data operations into:

```text
server/src/db.js
```

This makes it possible to replace the in-memory repository with a persistent database such as **PostgreSQL or MongoDB** in the future without redesigning the API routes.

---

## 🔒 Security

Dayflow implements several basic application security practices:

* Passwords are never stored in plaintext.
* Passwords are hashed using bcrypt.
* JWT tokens are used for authenticated sessions.
* Protected API endpoints verify JWTs.
* Role-based authorization is enforced on the server.
* HR-only operations cannot be performed simply by manipulating the frontend.
* Personal HR information is not sent to external AI services.

---

## 📁 Project Structure

```text
Dayflow/
│
├── client/
│   ├── src/
│   │   ├── api.ts
│   │   ├── main.tsx
│   │   ├── styles.css
│   │   └── extra.css
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── server/
│   ├── src/
│   │   ├── db.js
│   │   ├── index.js
│   │   └── seed.js
│   └── package.json
│
├── .env.example
├── ARCHITECTURE.md
├── DEMO_SCRIPT.md
├── package.json
└── README.md
```

---

## ⚙️ Installation

### Prerequisites

Make sure you have installed:

* Node.js
* npm

Check your installation:

```bash
node -v
npm -v
```

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Dayflow
```

### 2. Install backend dependencies

```bash
npm install --prefix server
```

### 3. Install frontend dependencies

```bash
npm install --prefix client
```

### 4. Configure environment variables

Create the required environment file using `.env.example` as a reference.

Do not commit real secrets, passwords, or JWT keys to GitHub.

---

## ▶️ Running the Application

### Start the backend

Open a terminal and run:

```bash
npm run server
```

The Express API will run at:

```text
http://localhost:4000
```

### Start the frontend

Open a second terminal:

```bash
npm run dev
```

Vite will start the frontend, usually at:

```text
http://localhost:5173
```

Open the URL displayed by Vite in your browser.

---

## 🌱 Seed Demo Data

To manually initialize the demonstration data:

```bash
npm run seed
```

The server also initializes the demo dataset when it starts.

---

## 👤 Demo Accounts

All demo accounts use:

```text
Password: Demo@123
```

| Email                | Role     |
| -------------------- | -------- |
| `priya@dayflow.demo` | HR Admin |
| `arjun@dayflow.demo` | Employee |
| `meera@dayflow.demo` | Manager  |

You can also create a new account through the registration screen.

Since this is a demo application without a real mail server, email verification is simulated through the application interface.

---

## 🧪 Example Workflow

A typical HR workflow in Dayflow looks like:

```text
Employee Registration
        ↓
Email Verification
        ↓
Login
        ↓
Employee Dashboard
        ↓
Check In / Check Out
        ↓
Apply for Leave
        ↓
HR Reviews Request
        ↓
Leave Approved
        ↓
Leave Balance Updated
        ↓
Attendance Updated
        ↓
Employee Notification
```

---

## 📊 Dashboard & Reporting

The dashboard provides information such as:

* Attendance statistics
* Leave information
* Payroll information
* Employee activity
* HR metrics
* Trend visualizations

The displayed values are calculated from the application's backend data rather than being hardcoded UI values.

---

## 🤖 Contextual HR Assistant

The Dayflow assistant is designed around the principle of **data grounding**.

Instead of sending employee information to an external AI model, the assistant retrieves the authenticated employee's current application data and generates deterministic responses.

For example:

```text
Employee:
"How much leave do I have remaining?"

        ↓

Authenticated employee data

        ↓

Leave balance calculation

        ↓

Dayflow Assistant

        ↓

"Your remaining leave balance is X days."
```

This approach keeps the demonstration self-contained and avoids exposing personal HR information to external services.

---

## 🧩 Current Limitations

This version intentionally uses simplified architecture for demonstration purposes.

* Employee data is stored in memory.
* Data resets when the backend restarts.
* There is no persistent production database.
* Email verification is simulated.
* Document upload and e-signature functionality are not implemented.
* Forgot-password functionality is currently a placeholder.
* Settings functionality is currently a placeholder.
* Organization-chart drag interactions are not implemented.

---

## 🚀 Future Improvements

Potential improvements for a production-ready version include:

* PostgreSQL or MongoDB persistence
* Redis-based session/cache management
* Real email verification
* Password reset functionality
* Employee document management
* E-signatures
* Advanced payroll processing
* Organization hierarchy visualization
* Audit logging
* Automated testing
* Docker containerization
* CI/CD deployment
* Cloud deployment
* Production-grade AI integration with strict data-access controls

---

## 🎯 Project Objectives

Dayflow aims to demonstrate how a modern full-stack application can combine:

* Secure authentication
* REST API design
* Role-based authorization
* Employee management
* Attendance automation
* Leave workflows
* Payroll management
* Data visualization
* Context-aware assistance
* Modular frontend/backend architecture

---

## 📚 Documentation

Additional project documentation:

* [`ARCHITECTURE.md`](ARCHITECTURE.md) — Application architecture and security design
* [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md) — Suggested 90-second demonstration workflow

---

## 👩‍💻 Author

**Kalikiri Sahithi**

B.Tech — Computer Science & Engineering

---

## 📄 License

This project is intended for educational and demonstration purposes.
