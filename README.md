<p align="center">
  <img src="frontend/public/clickbait-logo2.png" alt="ClickBait logo" width="320">
</p>

<h1 align="center">ClickBait</h1>

<p align="center"><strong>Simulate. Measure. Educate.</strong></p>

<p align="center">
  A full-stack cybersecurity awareness platform for authorized phishing simulations, employee training, and actionable campaign analytics.
</p>

<p align="center">
  <a href="#video-demo">Video demo</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#team">Team</a>
</p>

---

## Overview

Security awareness is not just about identifying mistakes — it is about helping people learn from them.

**ClickBait** closes the feedback loop between controlled phishing simulations and practical cybersecurity education. Managers can organize campaigns, measure the results and identify training priorities, while employees receive explanations of warning signs, complete awareness courses and track their own progress.

Developed by four students at the **Faculty of Sciences of Tunis (FST)** as an academic software engineering project.

| Delivery scope (final project report) | |
| :--- | :--- |
| 50 of 52 planned user stories delivered | 6 weeks of development |
| 3 role-based workspaces | 4 team members |

> **Educational use only:** ClickBait is a local academic prototype intended for authorized, consent-based simulations in a controlled environment. Its demonstration uses Mailpit instead of delivering messages to external mailboxes.

## Video demo

<p align="center">
  <a href="https://github.com/abderrahmenaissaoui/clickbait/raw/refs/heads/main/docs/demo/clickbait-demo.mp4">
    <img src="docs/demo/preview.jpg" alt="Watch the ClickBait demo: what happens after a phishing click?" width="680">
  </a>
</p>

<p align="center">
  <strong><a href="https://github.com/abderrahmenaissaoui/clickbait/raw/refs/heads/main/docs/demo/clickbait-demo.mp4">▶ Watch / download the 2-minute demo (MP4)</a></strong> ·
  <a href="docs/demo/clickbait-demo.mp4">View file</a>
</p>

The walkthrough follows a controlled simulation from campaign creation and Mailpit delivery through educational feedback, analytics, employee training, quiz results, risk scoring, PDF reporting and audit logging.

<sub>1:59 · Silent screen recording with English captions · French application interface</sub>

## Product preview

| Manager — campaign analytics | Employee — awareness dashboard |
| --- | --- |
| ![Campaign results showing delivery and engagement metrics](docs/screenshots/campaign-results.jpg) | ![Employee dashboard with risk score and course progress](docs/screenshots/employee-dashboard.jpg) |

<sub>Actual application screenshots with demonstration data. The application interface is in French; this README is in English.</sub>

<details>
<summary>Administrator — activity and audit log</summary>

![Administrator activity journal with test accounts and recorded events](docs/screenshots/audit-log.jpg)

</details>

## Features

### Manager workspace

- Manage employees, managers, departments and department assignments.
- Create campaigns using predefined awareness scenarios; manage, schedule, launch and complete campaigns.
- Review delivery status, simulated email opens and clicks, department-level training priorities and campaign trends.
- Monitor course completion across the organization and export PDF campaign reports.

### Employee workspace

- Receive educational feedback after interacting with a simulated email.
- Access three awareness courses, follow section-by-section progress and complete quizzes with answer feedback.
- Review personal simulation and quiz history.
- View a personal risk indicator combining simulation engagement and quiz performance; unavailable inputs are excluded from the calculation.

### Administrator workspace

- Manage companies and their status in a multi-company environment.
- View platform-level statistics and activity.
- Inspect audit records for authentication and administrative or campaign operations.

### The awareness loop

```mermaid
flowchart LR
    A["Controlled simulation"] --> B["Educational feedback"]
    B --> C["Courses and quizzes"]
    C --> D["Progress and analytics"]
    D --> A
```

## Architecture

ClickBait follows a client–server architecture with a modular REST API and a relational database. Docker Compose provides the local development environment.

```mermaid
flowchart LR
    U["Admin · Manager · Employee"] --> F["Angular frontend"]
    F -->|"REST / JWT"| A["Node.js · Express API"]
    A --> P["Prisma ORM"]
    P --> D[("PostgreSQL")]
    A --> M["Nodemailer · Mailpit"]
    A --> R["PDFKit reports"]
```

| Layer | Technology |
| --- | --- |
| Frontend | Angular 22, TypeScript, RxJS |
| Backend | Node.js 22, Express 5 |
| Data | PostgreSQL 16, Prisma 6 |
| Authentication | JWT, bcrypt |
| Local email testing | Nodemailer, Mailpit |
| Report generation | PDFKit |
| Environment | Docker Compose |
| Tests | Node.js test runner, Angular / Vitest |

### Security design

- Role-based access control in both the Angular application and Express API.
- JWT authentication, bcrypt password hashing, and password-change flows.
- Company-scoped data access and validation.
- Audit logging for important actions.
- Simulated interaction tracking and an awareness page rather than collection of a recipient's real credentials.

These are implemented design measures, not a claim of a completed security audit. Use only a trusted, isolated local environment; do not expose the development services to the public internet, reuse demo passwords, or target people without explicit authorization.

## Getting started

### Prerequisites

- Git
- Docker Desktop or Docker Engine with Docker Compose
- Available local ports: `4200`, `3000`, `5432`, `8025`, `1025`

### 1. Clone and configure

```bash
git clone https://github.com/abderrahmenaissaoui/clickbait.git
cd clickbait
```

Create a local environment file:

```bash
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead.

Edit `.env` and replace `JWT_SECRET` with a long random secret. Set appropriate local database credentials, and **never commit this file**.

### 2. Start the local services

```bash
docker compose up -V --build
```

Docker starts PostgreSQL, applies the Prisma migrations, generates the Prisma client and starts the API, frontend and Mailpit. Leave this terminal open and wait until the API is healthy.

### 3. Seed the demonstration data

Open a second terminal in the project directory:

```bash
docker compose run --rm -e SEED_DEMO=true backend npx prisma db seed
```

The seed creates example organizations, users, course content and awareness scenarios. It can be rerun without resetting the database.

### 4. Open the application

| Service | Local address |
| --- | --- |
| ClickBait application | [http://localhost:4200](http://localhost:4200) |
| API health check | [http://localhost:3000/api/health](http://localhost:3000/api/health) |
| Mailpit test inbox | [http://localhost:8025](http://localhost:8025) |

For a fresh, seeded local demonstration only:

| Role | Demo account | Demo password |
| --- | --- | --- |
| Administrator | `admin@clickbait.tn` | `Admin123` |
| Manager | `manager@acme.tn` | `Manager123` |
| Employee | `karim@acme.tn` | `Employe123` |

The manager and employee demo accounts require `SEED_DEMO=true`. These intentionally public seed passwords must never be used outside the local demo.

### 5. Explore the complete workflow

1. Sign in as Administrator to explore company management and the audit journal.
2. Sign in as Manager to explore campaign creation, organization management and reporting.
3. Use the seeded, isolated Mailpit inbox to inspect a simulated message and the associated awareness feedback.
4. Sign in as Employee to explore training, quizzes and personal progress.
5. Return to the Manager workspace to review campaign analytics and generate a PDF report.

### Development commands

| Task | Command |
| --- | --- |
| Start existing services | `docker compose up -V` |
| Rebuild services | `docker compose up -V --build` |
| API logs | `docker compose logs -f backend` |
| Restart the API | `docker compose restart backend` |
| Apply a new development migration | `docker compose exec backend npx prisma migrate dev --name description` |
| Open Prisma Studio | `docker compose exec backend npx prisma studio` |
| Stop services | `docker compose down` |

**Warning:** adding `-v` to `docker compose down` removes the PostgreSQL data volume.

## Repository structure

```text
clickbait/
├── frontend/
│   ├── public/              # Application assets
│   └── src/app/
│       ├── core/            # Authentication, guards and interceptors
│       ├── features/        # Role-based pages and application features
│       └── shared/          # Shared layouts and components
├── backend/
│   ├── src/
│   │   ├── routes/          # REST endpoints
│   │   ├── modules/         # Controllers and business services
│   │   ├── middleware/      # Authentication, authorization and errors
│   │   └── utils/           # Shared backend utilities
│   ├── prisma/
│   │   ├── schema.prisma    # Relational data model
│   │   ├── migrations/      # Database migration history
│   │   └── seed.js          # Local demonstration data
│   └── test/                # Backend tests
├── docs/                   # Product screenshots and video demo
├── docker-compose.yml
└── .env.example
```

## Project status and testing

The delivered academic version covers the core awareness loop for all three roles. The final project report records 50 of 52 user stories completed; alerting and suspicious-action detection were left outside the delivered scope.

To run the existing automated tests while the services are running:

```bash
docker compose exec backend npm test
docker compose exec frontend npm test
```

The final report identifies outstanding test maintenance and the absence of comprehensive integration/end-to-end tests. PDF reporting includes campaign and quiz indicators; training completion is available in the dedicated manager view but is not included in the current exported PDF.

ClickBait is a learning project, not a production-hardened security product.

## Team

Developed collaboratively at the Faculty of Sciences of Tunis, under the supervision of **Faouzi Moussa**. Contributions below reflect the team's final project report.

| Developer | Main contributions |
| --- | --- |
| [Abderrahmen Aissaoui](https://github.com/abderrahmenaissaoui) | End-to-end campaign workflow, scenarios, scheduling, simulation feedback and tracking, campaign trends, PDF export, responsive campaign UI |
| [Anas Eleuch](https://github.com/ELEUCHANAS) | JWT authentication, role middleware, Angular guards and interceptor, administration and audit logging |
| [Jasser Salhi](https://github.com/salhijasser2019-ship-it) | Docker environment, employee workspace, training content, quizzes, completion and risk indicators |
| [Mohamed Selim Talbi](https://github.com/selimtalbi) | Prisma schema and initial migrations, company organization, employee and department management, pull-request integration |

**Original collaborative repository:** [selimtalbi/clickbait](https://github.com/selimtalbi/clickbait)

This repository preserves the original project history and authorship. All four contributors deserve credit for the delivered application.

---

<p align="center"><strong>Build awareness, not blame.</strong></p>

