# School Library

A web app for running school libraries: books, loans, students and staff in one panel. Several schools can share one installation, each with its own data. The interface is in Turkish.

![Panel](https://i.imgur.com/yzpzLG8.png)

## What it does

- **Books** · add and list books, assign shelves and barcodes, mark a book as lost
- **Loans** · lend a book to a student, track due dates, extend, return
- **Students** · search and manage student records
- **School settings** · logo, default loan period, shelf labels, extension limit
- **Activity log** · who did what, and when
- **Platform admin** · manage schools and review applications sent from the public `/basvuru` form

## Roles

| Role | Access |
|:--|:--|
| `super_admin` | The whole platform, including schools and school applications |
| `school_admin` | Everything in their own school, including settings and staff |
| `staff` | Books, loans and students in their own school |

API routes check the session and scope every query to the signed-in user's school.

## Stack

Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · MongoDB with Mongoose · JWT sessions with `jose` · `bcryptjs` · Zod

## Run locally

Requirements: Node.js 20+ and a MongoDB instance.

```bash
npm install
cp .env.example .env
npm run dev
```

Then open [localhost:3000/giris](http://localhost:3000/giris).

| Variable | Required | Notes |
|:--|:--:|:--|
| `MONGODB_URI` | yes | MongoDB connection string |
| `JWT_SECRET` | yes | At least 32 characters |
| `SUPER_ADMIN_USERNAME` | | Creates the first platform admin on first run |
| `SUPER_ADMIN_PASSWORD` | | Used with the username above |
| `SUPER_ADMIN_EMAIL` | | Optional |

## Project structure

```
src/
├── app/
│   ├── api/       REST routes: auth, books, loans, students, staff, schools
│   ├── giris/     sign in
│   ├── basvuru/   public school application form
│   └── panel/     admin panel
├── lib/           auth, database connection, activity log
├── models/        Mongoose models
└── middleware.ts  protects /panel
```

## Limits

There are no automated tests yet. Tests for the loan rules (extension limit, lost books) come next.
