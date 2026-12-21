# Hi, I'm Shmuel 👋

**Software Developer | Full-Stack Development | AI Engineering**

I'm a Software Developer passionate about building software, solving complex problems, and continuously learning new technologies.

I have more than 2 years of hands-on experience developing and maintaining production applications, working on backend and frontend systems, and contributing to software architecture and technical decisions.

- 💻 Focused on building reliable and scalable applications.
- 🚀 Interested in backend development, system design, and AI engineering.
- 🤖 Exploring the world of AI Agents and LLM-powered applications.
- 📚 Always learning and improving my engineering skills.

---

## 🛠️ Tech Stack

**Languages**

- JavaScript
- TypeScript
- Python *(currently learning)*

**Frontend**

- React
- Next.js
- Vite
- HTML, CSS & SCSS

**Backend**

- Node.js
- Express.js
- REST APIs
- JWT Authentication

**Databases & Infrastructure**

- MongoDB & Mongoose
- SQL
- Redis
- Git & GitHub

**Development Tools**

- GitHub Actions (CI)
- ESLint
- AI-Assisted Development Tools

---

## 🚀 Featured Projects

### 1. Naya College – College Management System

**Technologies:** React 19, React Router, Vite, Node.js, Express 5, MongoDB (Mongoose), JWT, GitHub Actions

A full-stack college management system with four roles: admins approve registrations, manage students, lecturers and classes; lecturers schedule lessons and exams, take attendance and give grades; students see their schedule, grades with averages, and attendance percentage. Visitors can browse the public site, send contact requests, and register for an account that waits for admin approval.

**Highlights:**

- Layered backend architecture (route → auth → role check → controller → service → model), with permissions re-checked on the server for every request.
- Security: JWT in an httpOnly cookie, bcrypt password hashing, helmet headers and rate limiting.
- Soft deletes instead of hard deletes – lessons are cancelled, users deactivated and classes archived, and everything can be restored. Edited lessons keep their previous values so students can see what changed.
- Audit logging of important actions (with pino), API tests with node:test, supertest and an in-memory MongoDB, and a GitHub Actions CI pipeline running lint, build and tests.

🔗 [Repository](https://github.com/shmuelkalazan/Naya-collage)

### 2. Fighters Gym – Gym Branches & Class Booking Platform

**Technologies:** TypeScript, React 18, Vite, Jotai, React Router, i18next, OpenLayers, SCSS, Node.js, Express 5, MongoDB (Mongoose), JWT

A full-stack platform for a gym chain with branches across Israel. Members can find branches on an interactive map and book group classes (yoga, pilates, spinning, aerobics and CrossFit), trainers run their own classes, and admins manage branches, lessons and users.

**Highlights:**

- Written end-to-end in TypeScript – client and server.
- Role-based access for admins, trainers and members, with JWT authentication and bcrypt-hashed passwords.
- Class booking with capacity limits, past and upcoming schedules, and a payment-status flag on members.
- Interactive branch map built with OpenLayers, multi-language UI with i18next, and global state with Jotai.
- One command (`npm run dev`) runs the API and the client together from a single shared `.env` file, plus a seed script that generates realistic demo data (branches, trainers, members and hundreds of lessons).

🔗 [Repository](https://github.com/shmuelkalazan/Fighters-gym-)

---

## 🤖 AI Engineering – Currently Exploring

I'm expanding my knowledge and practical experience in AI engineering, focusing on:

- AI Agents
- Retrieval-Augmented Generation (RAG)
- Model Context Protocol (MCP)
- Large Language Models (LLMs)
- Prompt Engineering
- AI-powered applications

My goal is to combine strong software engineering foundations with modern AI technologies to build useful and intelligent applications.

---

## 📈 What I'm Currently Working On

- Improving my backend and system design skills.
- Exploring Python and its ecosystem.
- Building practical AI-powered applications.
- Learning more about scalable architectures and performance optimization.

---

## 🤝 Let's Connect

I'm always happy to connect with developers, engineers, and people working on interesting technologies.

- **LinkedIn:** [linkedin.com/in/shmuel-kalazan](https://www.linkedin.com/in/shmuel-kalazan/)
- **GitHub:** [@shmuelkalazan](https://github.com/shmuelkalazan)

---

⭐ Thanks for visiting my profile!
