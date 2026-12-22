<div align="center">

# Motorversity

**An online training platform for a vehicle academy, designed, built and shipped by me as the sole developer.**

[![Live site](https://img.shields.io/badge/Live-motorversity.co.in-F05A0A?style=for-the-badge)](https://motorversity.co.in)

![Django](https://img.shields.io/badge/Django_5-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_Lightsail-FF9900?logo=amazonaws&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451)

![Motorversity](motorversity-cover.png)

</div>

> **About this repository.** This is a case study, not the source code. Motorversity is a client project, so the code lives in a private repository. This page shows what I built, how it is put together, and how I worked. I am happy to walk through the code in an interview.

## Overview

Motorversity teaches automotive repair skills such as ECU repair and programming, autotronics (vehicle electronics diagnosis), and EV and hybrid systems. The academy needed one place for everything: a public website, a student learning portal, online payments, and an admin panel to run the business.

I built the whole platform from scratch and launched it in production, from architecture and technical decisions to testing and deployment.

| | |
|---|---|
| **Role** | Sole developer |
| **Timeline** | Oct 2026 to Dec 2026 |
| **Status** | Live at [motorversity.co.in](https://motorversity.co.in) |
| **Stack** | Django 5, Django REST Framework, React 19, Tailwind CSS 4, PostgreSQL, Razorpay, MSG91, AWS Lightsail |

## What I built

- **Public website.** A course catalogue for cars, bikes, trucks, EVs and hybrids, with search, sort, level and access filters, free demo videos, clear pricing and lifetime-access badges.
- **Student portal.** OTP login, video lessons, progress tracking and live-class access.
- **Payments.** Razorpay checkout with automated enrollment and payment reconciliation through webhooks.
- **Admin panel.** Staff manage courses, content and students from the Django Admin.

### Course discovery and enrollment

![Course discovery and enrollment](motorversity-course-discovery.png)

### Course groups built around real workshop skills

![Course groups](motorversity-course-groups.png)

### Built for the phone in every pocket

Most students open the site on a phone, so every screen is designed and tested at 375 px first.

![Mobile first](motorversity-mobile-first.png)

## Architecture

One platform on AWS Lightsail in Mumbai, with separate staging and production environments.

![Architecture](motorversity-architecture.png)

| Layer | Details |
|---|---|
| **Edge** | Nginx with HTTPS (Let's Encrypt), rate limits, security headers and fail2ban |
| **Front end** | React 19, built with Vite, styled with Tailwind CSS 4, routed with React Router, served as static files |
| **Back end** | Django 5 and Django REST Framework on Gunicorn, with passwordless OTP login (JWT) and role-based access across five roles: student, instructor, counselor, sales and admin |
| **Database** | PostgreSQL, a managed database on a private network, with least-privilege roles |
| **Files** | Course pictures are public; student-only files stay private and are never public |
| **Integrations** | Razorpay (payments and webhooks), MSG91 (SMS and WhatsApp codes), email (login codes and receipts), video hosting for course playback |
| **Backups** | Nightly database and media backups to Amazon S3, with a tested restore drill |

## Engineering practices

- **2,700+ automated tests.** A GitHub Actions pipeline runs the full suite, lint and build on every push, and fails on known-vulnerable packages.
- **Load tested.** 90 concurrent logged-in students on staging, with every API at p95 under 145 ms and zero server errors.
- **Query performance.** Database reads on the course catalogue API cut by about 96% (page 1: 41.2 ms to 1.5 ms on a 200-course test database) by replacing a joined aggregate with a subquery.
- **Staging first.** Every change goes to staging, then production.
- **Safe deploys.** Atomic deploys with automatic rollback.
- **Recoverable.** Nightly backups, and a restore that I have actually tested.
- **Secure by default.** Rate limiting, security headers, private student files, least-privilege database roles, and a read-only security review of login, access checks, payments and student data.

## How I work with AI

I built Motorversity with Claude Code as my AI pair-programmer. I made the decisions and reviewed the results, and the AI did the typing and the checking. Every feature went through the same loop before it reached production.

![AI-assisted development workflow](motorversity-ai-workflow.png)

- **65 written task plans**, each with requirements and acceptance criteria.
- **3 custom agents** for QA, security review and Git review.
- **7 custom skills** covering PostgreSQL design, migrations, query performance, security, testing, data integrity and payments.
- **MCP browser tools** for desktop and mobile testing.
- **Git hooks** that block secrets and badly named files.

I plan the work, read every result, approve each commit and run the deploys myself.

## What I learned

Building a production application with AI taught me that clear requirements, good engineering practices and human judgment matter more, not less, when the tools get faster.

## Contact

**Aniket Shewale**, Python and Django developer, Bengaluru

[LinkedIn](https://www.linkedin.com/in/aniket-shewale-dev/) · [GitHub](https://github.com/AniketShewale08)

---

<sub>Motorversity name, logo and website content belong to Motorversity. Screenshots are shown here to describe my work on the platform.</sub>
