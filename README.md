<!--
  ╔══════════════════════════════════════════════════════════════════════════════╗
  ║                     TRIKUU — FULL-STACK DEVELOPER                             ║
  ║                        GitHub Profile README                                 ║
  ╚══════════════════════════════════════════════════════════════════════════════╝
  Generated with precision. Designed for impact.
-->

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=32&duration=3000&pause=1000&color=00D4AA&center=true&vCenter=true&width=800&lines=Full-Stack+Developer;Python+%7C+Ruby+%7C+JavaScript;Security+Enthusiast;Building+Real+Systems" alt="Typing animation" />
</p>

---

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,ruby,sinatra,postgresql,sqlite,html,css,js,bootstrap,git,docker,linux,vim" alt="Tech Stack" />
</p>

---

## 👨‍💻 About Me

Hi, I'm **Rohan** — a developer from Vizianagaram, India who mainly works with **Python** and **Ruby** on the backend.

I learn best by building complete projects end to end. My recent work includes a Flask + PostgreSQL task marketplace with Razorpay payments (**ZipTask**), a Ruby/Sinatra online examination system, and a small Flask + SQLite expense tracker with Chart.js visualizations. Alongside web development, I've been studying cryptography by implementing algorithms from scratch — from classical ciphers to RSA, AES, and Diffie–Hellman — in Python and C.

I care about clean structure, secure defaults, and documentation that actually helps the next person (or future me) understand the code. This profile is a record of that learning process — mistakes, iterations, and all.

- 🔨 **Currently building:** backend applications with Flask, PostgreSQL, and payment integrations
- 🔐 **Exploring:** cryptography, authentication, and secure application design
- 🌱 **Learning in public:** one repository, one README, one commit at a time
- 📫 **Reach me:** LinkedIn or email below

---

## 🛠 Technical Arsenal

### **Languages & Runtimes**
| Proficiency | Technologies |
|:---:|:---|
| ![Expert](https://img.shields.io/badge/-Expert-00D4AA?style=flat-square) | **Python 3.10+**, **Ruby 3.x** |
| ![Advanced](https://img.shields.io/badge/-Advanced-FF6B6B?style=flat-square) | **JavaScript (ES6+)**, **SQL** |
| ![Learning](https://img.shields.io/badge/-Learning-4ECDC4?style=flat-square) | **Rust**, **Go**, **TypeScript** |

### **Frameworks & Libraries**
```
Backend:     Flask, SQLAlchemy, Flask-Migrate, JWT (PyJWT), Sinatra, ActiveRecord-ish
Frontend:    Bootstrap 5, Chart.js, Vanilla JS (ES6 Modules), Jinja2, ERB
Auth:        Werkzeug Security, HTTP-only Cookie JWT, Razorpay OAuth
Payments:    Razorpay Checkout, Webhook Verification, Signature Validation
Crypto:      PyCryptodome (RSA, AES, DES, EAX/GCM modes), Custom Implementations
```

### **Databases & Infrastructure**
| Category | Tools |
|:---|:---|
| **Relational** | PostgreSQL (Production), SQLite (Development), Migrations (Alembic/Flask-Migrate) |
| **Caching/Session** | Redis (planned), HTTP-only Cookies, Server-side Sessions |
| **Deployment** | Render, Gunicorn, NGINX (config), Docker (learning), ngrok (tunneling) |
| **Version Control** | Git, GitHub Actions (CI/CD), Conventional Commits |

### **Security & Cryptography**
```
Implemented:  RSA-2048 (PKCS#1 OAEP), AES-256-GCM/EAX, DES, Diffie-Hellman,
              Shamir's Secret Sharing, Chinese Remainder Theorem, Digital Signatures (DSS)
Concepts:     Zero-Knowledge Proofs (learning), Side-channel Resistance, Key Derivation
```

---

## 🚀 Featured Projects

### **ZipTask** — *Full-Stack Task Marketplace with Wallet & Payments*
> **Flask + PostgreSQL + Razorpay + JWT** — A production-ready local task marketplace where users post INR-budgeted tasks, request to join, and creators assign performers. 95/5% wallet split on completion.

| Feature | Implementation |
|:---|:---|
| **Auth** | JWT in HTTP-only cookies, password hashing (Werkzeug), admin bootstrap |
| **Payments** | Razorpay order creation → checkout → signature verification → wallet credit |
| **Database** | PostgreSQL with Alembic migrations, proper indexing, foreign keys |
| **Architecture** | Blueprint-based modular routes (auth, tasks, wallet, admin) |
| **Admin** | Dashboard with user/task/wallet management, password reset flow |

**Tech Stack:** `Python` `Flask` `PostgreSQL` `SQLAlchemy` `Razorpay` `JWT` `Bootstrap 5` `Alembic` `Gunicorn`

[![View Repository](https://img.shields.io/badge/-View_Repository-00D4AA?style=for-the-badge&logo=github&logoColor=0D1117)](https://github.com/Trikuu/Zip-Task)

---

### **Cryptography Lab** — *26 Classical & Modern Crypto Implementations*
> **Python + C** — Educational deep-dive into cryptographic primitives. From Caesar cipher to RSA-2048, AES-GCM, Diffie-Hellman, and Shamir's Secret Sharing.

| Algorithm | Language | Mode/Details |
|:---|:---:|:---|
| **RSA** | Python | 2048-bit, PKCS#1 OAEP, SHA-256 |
| **AES** | Python | 256-bit, EAX (authenticated), GCM |
| **DES** | Python | ECB/CBC modes, PKCS#7 padding |
| **Diffie-Hellman** | Python | Key exchange with safe primes |
| **DSS** | Python | DSA signatures, SHA-256 |
| **Chinese Remainder Theorem** | Python | CRT optimization for RSA |
| **Shamir's Secret Sharing** | Python | Threshold scheme (k-of-n) |
| **RC4 / Playfair / Hill / Vigenère** | C / Python | Classical ciphers |

**Learning Path:** Symmetric → Asymmetric → Key Exchange → Signatures → Secret Sharing

[![View Repository](https://img.shields.io/badge/-View_Repository-00D4AA?style=for-the-badge&logo=github&logoColor=0D1117)](https://github.com/Trikuu/cryptography)

---

### **Safe Exam Software** — *AI-Assisted Secure Examination Platform*
> **Ruby (Sinatra) + JSON Storage + Face Detection** — Online exam system with real-time proctoring, suspicious activity detection, and automated scoring.

| Module | Description |
|:---|:---|
| **Face Detection** | Integrated computer vision for identity verification |
| **Activity Monitoring** | Tab switching, copy-paste, idle detection alerts |
| **Exam Engine** | Timed exams, question randomization, auto-scoring |
| **Role System** | Admin (CRUD exams/questions/users) ↔ Student (take exams) |
| **Data Layer** | JSON file storage (users, questions, schedules, attempts) |

**Stack:** `Ruby` `Sinatra` `ERB` `JavaScript` `Computer Vision` `JSON` `ngrok` `SurrealDB`

[![View Repository](https://img.shields.io/badge/-View_Repository-00D4AA?style=for-the-badge&logo=github&logoColor=0D1117)](https://github.com/Trikuu/safe-exam-software)

---

### **Expense Tracker** — *Visual Personal Finance Dashboard*
> **Flask + SQLite + Chart.js** — Clean expense tracking with category analytics, monthly trends, and comparative reporting.

| Feature | Implementation |
|:---|:---|
| **Visualizations** | Pie chart (category breakdown), Bar chart (monthly trends) |
| **Analytics** | Month-over-month comparison, percentage change calculation |
| **CRUD** | Add/Delete expenses, category management, date filtering |
| **Database** | SQLite with auto-schema creation, parameterized queries |

**Stack:** `Python` `Flask` `SQLite` `Chart.js` `Jinja2` `Bootstrap 5`

[![View Repository](https://img.shields.io/badge/-View_Repository-00D4AA?style=for-the-badge&logo=github&logoColor=0D1117)](https://github.com/Trikuu/expense-tracker)

---

## 📊 GitHub Analytics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Trikuu&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Trikuu&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Trikuu&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Trikuu&theme=tokyonight&no-frame=true&no-bg=true&margin-w=15&margin-h=15" alt="Trophies" />
</p>

---

## 📈 Contribution Graph

<p align="center">
  <img src="https://ghchart.rshah.org/00D4AA/Trikuu" alt="Contribution Chart" />
</p>

---

## 🤝 Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/chaitanya-rohan/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto: chaitanyarohan11@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Trikuu" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Trikuu&color=00D4AA&style=for-the-badge&label=Profile+Views" alt="Profile Views" />
</p>

---

<p align="center">
  <sub>Built with <span style="color: #00D4AA;">◈</span> using JetBrains Mono, Tokyo Night palette, and a love for clean docs.</sub>
  <br />
  <sub>Last updated: <span id="date"></span></sub>
</p>

<script>
  document.getElementById('date').textContent = new Date().toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });
</script>

---

<!--
  ╔═══════════════════════════════════════════════════════════════════════════════╗
  ║  FOOTER: This README lives in the special 'Trikuu' repository (same as       ║
  ║  username) which GitHub automatically displays on the profile page.          ║
  ║                                                                              ║
  ║  To deploy: Create a public repo named 'Trikuu' and push this file as        ║
  ║  README.md to the default branch.                                            ║
  ╚══════════════════════════════════════════════════════════════════════════════╝
-->