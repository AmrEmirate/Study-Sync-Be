# Study-Sync-Be

Backend REST API powering the **StudySync** Android task management application, built with **Node.js**, **Express**, **Prisma ORM**, and **PostgreSQL**.

## Key Features
- **Authentication**: Email OTP verification via `nodemailer` and Google Sign-In token verification (`google-auth-library`).
- **Task & Schedule API**: Full CRUD endpoints for tasks, deadlines, and user profiles.
- **Database Persistence**: Managed with Prisma ORM (`@prisma/adapter-pg`) and PostgreSQL.

## Tech Stack
- **Backend**: Node.js, Express, JavaScript
- **Database**: PostgreSQL, Prisma ORM
- **Auth & Email**: Google Auth Library, Nodemailer
