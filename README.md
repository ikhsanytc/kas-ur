 <div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:581c30,50:8b2942,100:c05a70&height=180&section=header&text=Kas-Ur&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Class%20Financial%20Management%20System&descAlignY=60&descSize=16" width="100%" alt="Kas-Ur Banner" />

  <h1>Kas-Ur</h1>
  <p><strong>A Simple Way to Manage Class Finances.</strong></p>
  <p>
    A web-based application for managing class cash contributions, expenses, and financial records.
  </p>

  <a href="https://kas-ur.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-Visit_Application-8b2942?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <a href="https://github.com/ikhsanytc/kas-ur">
    <img src="https://img.shields.io/badge/Source_Code-GitHub-18181b?style=for-the-badge&logo=github&logoColor=white" alt="Source Code" />
  </a>

  <br />

  <img src="https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=nextdotjs" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Supabase-Database-3ecf8e?style=flat-square&logo=supabase" alt="Supabase" />
  <img src="https://img.shields.io/badge/Bun-1.4.2-fbf0df?style=flat-square&logo=bun&logoColor=black" alt="Bun" />

</div>

---

## About

**Kas-Ur** is a class cash management application designed to simplify classroom financial administration.

Managing class contributions manually can become confusing when tracking student payments, recording expenses, and preparing financial reports.

Kas-Ur brings these activities into one centralized platform, helping class treasurers organize financial records and students monitor their payment status.

Originally developed for **XI PPLG 2**, this project aims to make classroom financial management more organized, transparent, and accessible.

## Features

### Cash Payment Management

- Record student cash contributions.
- Monitor individual payment statuses.
- Organize payments by collection periods.
- View payment history.
- Track outstanding payments.

### Financial Management

- Record class expenses.
- Monitor incoming and outgoing funds.
- Keep financial records organized.
- Track the class cash balance.

### Financial Reports

- Generate reports from financial records.
- Export data into Excel-compatible spreadsheets.
- Simplify financial documentation.

### Role-Based Access

Different roles have different responsibilities within the application.

| Role      | Responsibilities                                    |
| --------- | --------------------------------------------------- |
| Admin     | Manage application data and class configuration     |
| Treasurer | Manage payments, expenses, and financial reports    |
| Member    | Monitor payment status and access payment reminders |

### Security

- Supabase authentication.
- Role-based authorization.
- Row Level Security (RLS).
- Protected database access.

---

## Application Screenshots

Take a closer look at Kas-Ur and explore its key features.

### 1. Landing Page

The main page introducing Kas-Ur and its purpose in simplifying classroom financial management.

<div align="center"><img src="public/screenshots/landing.png" width="100%" alt="Kas-Ur Landing Page" /></div>

### 2. Student Payment Information

Students can review their required cash contributions, payment history, and outstanding weekly payments.

<div align="center">
<img src="public/screenshots/student-payment.png" width="100%" alt="Student Payment Information" />
</div>

### 3. Treasurer Dashboard

A centralized dashboard providing the treasurer with an overview of class finances, payment statistics, income, and expenses.

<div align="center">
<img src="public/screenshots/treasurer-dashboard.png" width="100%" alt="Treasurer Dashboard" />
</div>

### 4. Expense Management

The expense management page allows the treasurer to record, review, and manage classroom expenditures.

<div align="center">
<img src="public/screenshots/expenses.png" width="100%" alt="Expense Management" />
</div>

---

## Tech Stack

### Frontend

| Technology     | Purpose         |
| -------------- | --------------- |
| Next.js 16     | React framework |
| React 19       | User interface  |
| TypeScript     | Type safety     |
| Tailwind CSS 4 | Styling         |
| Lucide React   | Icon library    |

### Backend & Database

| Technology    | Purpose                 |
| ------------- | ----------------------- |
| Supabase      | Backend services        |
| PostgreSQL    | Relational database     |
| Supabase Auth | Authentication          |
| Supabase RLS  | Database access control |

### Forms & Data Processing

| Technology      | Purpose                |
| --------------- | ---------------------- |
| React Hook Form | Form management        |
| Zod             | Schema validation      |
| ExcelJS         | Spreadsheet generation |

### Development & Deployment

| Technology | Purpose                     |
| ---------- | --------------------------- |
| Bun        | Package manager and runtime |
| ESLint     | Code quality                |
| Vercel     | Deployment                  |

---

## Getting Started

Follow these instructions to run Kas-Ur locally.

### Prerequisites

Make sure you have installed:

- [Bun](https://bun.sh/)
- [Git](https://git-scm.com/)
- A [Supabase](https://supabase.com/) project

### 1. Clone the Repository

```bash
git clone https://github.com/ikhsanytc/kas-ur.git
cd kas-ur
```

### 2. Install Dependencies

```bash
bun install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the project root.

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Replace the placeholder values with your Supabase project credentials. Make sure the variable names match those used by the application.

**Security:** Never expose your Supabase service role key in client-side environment variables.

### 4. Configure Supabase

Prepare your Supabase project:

1. Create a Supabase project.
2. Configure the database schema.
3. Apply the required SQL migrations.
4. Configure authentication.
5. Review and configure Row Level Security policies.

### 5. Start the Development Server

```bash
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command         | Description                  |
| --------------- | ---------------------------- |
| `bun dev`       | Start development server     |
| `bun run build` | Build production application |
| `bun start`     | Start production server      |
| `bun run lint`  | Run ESLint                   |

---

## Project Goals

Kas-Ur was created to address common challenges in classroom financial administration.

- Improve transparency in class financial records.
- Reduce errors in manual payment tracking.
- Simplify financial reporting.
- Make payment information easier to access.
- Provide a centralized financial management system.

## Security Notice

If you deploy your own instance of Kas-Ur:

- Never commit `.env.local` or other secret files.
- Never expose service role credentials.
- Review database access policies before deployment.
- Restrict access according to user roles.
- Follow secure authentication practices.

---

## Author

**Muhammad Ikhsan**

Software Developer from Indonesia.

- GitHub: [@ikhsanytc](https://github.com/ikhsanytc)
- Portfolio: [ikhsanytc.vercel.app](https://ikhsanytc.vercel.app)
- Email: [ikhsanm181209@gmail.com](mailto:ikhsanm181209@gmail.com)

---

<div align="center">

**Kas-Ur — Better Records, Better Class Management.**

<sub>Built with care to make classroom financial management simpler.</sub>

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:581c30,50:8b2942,100:c05a70&height=100&section=footer" width="100%" alt="Footer" />

</div>
