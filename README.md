# Library Management System

**Author:** Abhishek Gupta — B.Tech CSE (Data Science), 3rd Year (2024–2028), Roll No. 202410101150131, Shri Ramswaroop Memorial University, Lucknow · Lucknow · Phone: 9026093502 · Email: abhisheklucky65@gmail.com · LinkedIn: linkedin.com/in/abhishek-gupta-6b1867338 · GitHub: https://github.com/abhisheklucky65-hash/library-management-system

MERN full-stack app for a college library — books, borrowing, and reading-hall seat booking. Built for the AWS Capstone (uses EC2, S3, IAM, EBS, VPC, ELB, Auto Scaling — see `aws/architecture.md`).

## Features
- **Roles:** Admin, Librarian, Student (JWT auth)
- **Books:** add / edit / delete, search, book covers (upload, JPG/PNG max 2 MB)
- **Borrowing:** 14-day loan, max 3 active borrows, ₹10/day overdue fine
- **Seats:** 30 seats — Floor 1: 1–15 Reading Hall A, Floor 2: 16–30 Reading Hall B; book by date + Morning / Afternoon / Evening / Full Day, double-booking prevented
- **Dashboard:** totals for books, borrows, users, seats
- **API:** `GET /health` → `{"status":"ok"}`, base `/api/v1`

## Tech
Backend: Node.js + Express + MongoDB (Mongoose), JWT, bcrypt, helmet, rate-limit.
Frontend: React 18 + Vite, React Router, Axios.

## Run locally
```bash
# Backend
cd backend
cp .env.example .env   # fill MONGO_URI and JWT_SECRET — never commit .env
npm install
npm run seed           # 3 demo users, 12 books, 30 seats
npm start              # http://localhost:5000

# Frontend (new terminal)
cd frontend
cp .env.example .env
npm install
npm run dev            # http://localhost:5173
```

Demo logins (after seed): `admin@demo.com / Admin@123`, `librarian@demo.com / Librarian@123`, `student@demo.com / Student@123`.

## AWS deploy
See `aws/architecture.md` for the full plan (Mumbai `ap-south-1`, `library-vpc` 10.0.0.0/16, ALB + ASG min 1 / desired 2 / max 3). Delete the same day with `bash aws/cleanup.sh` — the ALB costs ~₹1,400/month if left running.

> ⚠️ Before any deploy, rotate the MongoDB Atlas password if it was ever committed to a public repo (see `aws/architecture.md` — Blockers). Secrets go only in env vars, never in git.

## Author
- **Name:** Abhishek Gupta
- **College:** Shri Ramswaroop Memorial University, Lucknow
- **Course:** B.Tech CSE (Data Science), 3rd Year, 2024–2028
- **Roll No.:** 202410101150131
- **Email:** abhisheklucky65@gmail.com
- **Phone:** 9026093502
- **LinkedIn:** linkedin.com/in/abhishek-gupta-6b1867338
- **GitHub:** github.com/abhisheklucky65-hash
