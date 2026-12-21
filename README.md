<!-- ==================== ANIMATED HEADER ==================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1D4ED8,100:38BDF8&height=230&section=header&text=Hamad%20Tahir&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Full%20Stack%20Developer%20%7C%20Backend%20Engineering&descAlignY=56&descSize=18" width="100%" />
</p>

<h1 align="center">
  Hi, I'm Hamad Tahir
  <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="32" />
</h1>

<h3 align="center">Full Stack Developer · Backend Engineering · Software Engineering Student</h3>

<p align="center">
  <a href="https://github.com/Hamadtahir7">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=Building+Scalable+Full+Stack+Applications;Designing+Backend+Systems+with+NestJS;Queues%2C+Workers+%26+Background+Jobs;Exploring+AI-Powered+Applications;Turning+Ideas+Into+Working+Software" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Hamadtahir7" title="Visit my GitHub">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/hamadtahir7/" title="Connect on LinkedIn">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:hamadtahir825@gmail.com" title="Send me an email">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Hamadtahir7&label=Profile%20Views&color=38BDF8&style=for-the-badge" title="Profile views" />
</p>

---

<!-- ==================== ABOUT ME ==================== -->
## 👨‍💻 About Me

<table>
<tr>
<td width="55%" valign="top">

- 🎓 BS Software Engineering student at **IMS, Peshawar**
- 💻 I build complete apps — from database schema to UI
- ⚙️ Backend focus: REST APIs, auth, queues, scalable systems
- 🤖 Exploring AI integrations with LLM APIs
- 🤝 Team lead experience: sprint planning & PR reviews
- 🚀 Always learning, always shipping

> *I build systems end to end — from the database schema to the pixel on screen.*

</td>
<td width="45%" valign="top">

```javascript
const hamad = {
  role: "Full Stack Developer",
  education: "BS Software Engineering",
  focus: ["Backend", "System Design", "AI"],
  learning: ["NestJS", "Docker", "Architecture"],
  goal: "Become a strong software engineer"
};
```

</td>
</tr>
</table>

---

<!-- ==================== TECH STACK (hover for names) ==================== -->
## 🛠️ Tech Stack

<sub>💡 Hover over any icon to see its name</sub>

| | |
|---|---|
| **Frontend** | <img src="https://skillicons.dev/icons?i=html" title="HTML5" height="44"/> <img src="https://skillicons.dev/icons?i=css" title="CSS3" height="44"/> <img src="https://skillicons.dev/icons?i=js" title="JavaScript" height="44"/> <img src="https://skillicons.dev/icons?i=ts" title="TypeScript" height="44"/> <img src="https://skillicons.dev/icons?i=react" title="React" height="44"/> <img src="https://skillicons.dev/icons?i=nextjs" title="Next.js" height="44"/> <img src="https://skillicons.dev/icons?i=tailwind" title="Tailwind CSS" height="44"/> |
| **Backend** | <img src="https://skillicons.dev/icons?i=nodejs" title="Node.js" height="44"/> <img src="https://skillicons.dev/icons?i=express" title="Express.js" height="44"/> <img src="https://skillicons.dev/icons?i=nestjs" title="NestJS" height="44"/> <img src="https://skillicons.dev/icons?i=python" title="Python" height="44"/> |
| **Database & ORM** | <img src="https://skillicons.dev/icons?i=postgres" title="PostgreSQL" height="44"/> <img src="https://skillicons.dev/icons?i=mysql" title="MySQL" height="44"/> <img src="https://skillicons.dev/icons?i=prisma" title="Prisma ORM" height="44"/> <img src="https://skillicons.dev/icons?i=redis" title="Redis" height="44"/> |
| **Tools** | <img src="https://skillicons.dev/icons?i=git" title="Git" height="44"/> <img src="https://skillicons.dev/icons?i=github" title="GitHub" height="44"/> <img src="https://skillicons.dev/icons?i=docker" title="Docker" height="44"/> <img src="https://skillicons.dev/icons?i=vscode" title="VS Code" height="44"/> <img src="https://skillicons.dev/icons?i=postman" title="Postman" height="44"/> <img src="https://skillicons.dev/icons?i=linux" title="Linux" height="44"/> |

---

<!-- ==================== CURRENT FOCUS ==================== -->
## 🎯 Currently Focusing On

<details>
<summary><b>🔍 Click to see what I'm working on right now</b></summary>
<br>

| Area | Topics |
|---|---|
| 🏗️ Architecture | NestJS, Clean Architecture, System Design |
| 🔐 Security | Authentication & Authorization |
| 🗄️ Data | Database Design & Query Optimization |
| ⚡ APIs | REST API Development & Documentation |
| 🔄 Async | Background Jobs with BullMQ + Redis |
| 🤖 AI | LLM API Integration |
| 🐳 DevOps | Docker & Deployment |
| 🧪 Quality | Testing & Code Quality |

</details>

---

<!-- ==================== PROJECTS (click to expand) ==================== -->
## 🚀 Featured Projects

<sub>👇 Click a project to expand it</sub>

<details open>
<summary><h3>🛡️ ClauseGuard — AI-Powered Contract Analysis</h3></summary>

An AI-powered platform that helps users understand legal documents, flag risky clauses, and compare contract versions.

**✨ Key Features**
- 📄 Contract upload & document processing
- 🧠 AI-powered clause analysis with risk identification & suggestions
- 🔀 Contract version comparison
- ✅ NDA checklist management
- ⚙️ User settings & profile management
- 🔄 Background processing with job queues

**🏗️ Architecture**

```mermaid
flowchart LR
    U[👤 User] --> F[Next.js Frontend]
    F -->|REST API| B[NestJS Backend]
    B --> DB[(PostgreSQL + Prisma)]
    B -->|enqueue job| Q[BullMQ + Redis]
    Q --> W[Worker]
    W -->|analyze clauses| AI[Groq AI]
    W -->|save results| DB
```

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/BullMQ-FF6B35?style=flat-square" />
  <img src="https://img.shields.io/badge/Groq_AI-F55036?style=flat-square" />
</p>

</details>

<details>
<summary><h3>💰 PriceWise AI — Smart Price Comparison</h3></summary>

Helps users find better prices and make smarter shopping decisions.

**✨ Key Features**
- 🔎 Product search via SerpAPI & price comparison
- 🕸️ Web scraping & data extraction
- 🔐 Google authentication
- ❤️ Wishlist & price alerts
- 📊 Search history & dashboard
- 📧 Email notifications on price changes

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SerpAPI-4285F4?style=flat-square" />
  <img src="https://img.shields.io/badge/Web_Scraping-555555?style=flat-square" />
</p>

</details>

<details>
<summary><h3>🤝 SkillSwap Hub — Skill Exchange Platform</h3></summary>

Connects people who want to trade skills and learn from each other.

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

</details>

<details>
<summary><h3>🏦 LoanFlow — Loan Management System</h3></summary>

Manages loan applications and their approval workflows.

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
</p>

</details>

---

<!-- ==================== COLLABORATION ==================== -->
## 🤝 Development & Collaboration

<details>
<summary><b>How I work in teams</b></summary>
<br>

- 📋 Agile sprint planning & task distribution
- 🌿 Git branching strategy & pull request reviews
- 🔗 Frontend ↔ backend integration
- 📝 API documentation & testing
- 🔬 Technical research
- 📚 Project documentation

</details>

---

<!-- ==================== GITHUB STATS ==================== -->
## 📊 GitHub Analytics

<table align="center">
<tr>
<td><img height="170" src="https://github-readme-stats.vercel.app/api?username=Hamadtahir7&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" /></td>
<td><img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hamadtahir7&layout=compact&theme=tokyonight&hide_border=true" /></td>
</tr>
</table>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Hamadtahir7&theme=tokyonight&hide_border=true&background=0D1117" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Hamadtahir7&bg_color=0D1117&color=38BDF8&line=2563EB&point=FFFFFF&area=true&hide_border=true" width="100%" />
</p>

---

<!-- ==================== CONTRIBUTION SNAKE ==================== -->
## 🐍 Contribution Snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hamadtahir7/Hamadtahir7/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Hamadtahir7/Hamadtahir7/output/github-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/Hamadtahir7/Hamadtahir7/output/github-snake.svg" />
  </picture>
</p>

---

<!-- ==================== TROPHIES ==================== -->
## 🏆 GitHub Trophies

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Hamadtahir7&theme=tokyonight&no-frame=true&no-bg=true&margin-w=10&column=6" width="100%" />
</p>

---

<!-- ==================== CONNECT ==================== -->
<h2 align="center">🤝 Let's Connect</h2>

<p align="center">
  I'm always up for learning, building meaningful projects, and connecting with other developers.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/hamadtahir7/" title="Let's connect!">
    <img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:hamadtahir825@gmail.com" title="Drop me an email">
    <img src="https://img.shields.io/badge/Send_Me_an_Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=500&lines=Keep+learning.+Keep+building.+Keep+growing.;Thanks+for+visiting!+%E2%AD%90" />
</p>

<!-- ==================== ANIMATED FOOTER ==================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:2563EB,100:0F172A&height=120&section=footer&animation=twinkling" width="100%" />
</p>
