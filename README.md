<!-- ================= HEADER ================= -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50%:0ea5e9,100%:6366f1&height=200&section=header&text=Priyanshu%20Swarup&fontSize=54&fontColor=ffffff&fontAlignY=40" width="100%" alt="Priyanshu Swarup"/>

  <h3>Backend &amp; AI Engineer &nbsp;|&nbsp; Python · FastAPI · RAG</h3>
</div>

<p align="center">
  <a href="https://github.com/Priyanshu141202">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=720&height=40&lines=Building+backends+that+scale+%26+AI+that+stays+grounded;RAG+%7C+LLMs+%7C+AI+Agents+%7C+Tool+Calling;Python+%C2%B7+FastAPI+%C2%B7+PostgreSQL+%C2%B7+pgvector;Backend+for+India%27s+public+health+network" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/priyanshuswarup/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:its.priyanshu404@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=Priyanshu141202&label=Profile%20Views&color=6366f1&style=for-the-badge" alt="Profile views"/>
</p>

---

## 💫 About Me

I'm a **backend and AI engineer** who builds with **Python, FastAPI, PostgreSQL, Redis and Docker**, with hands-on experience in **RAG and LLM-powered applications** and working experience in **React**.

I love exploring new technologies and experimenting with AI and LLMs to turn ideas into real-world applications.

- 🏥 Building **patient registration, identity and emergency-admission modules** for India's public health network at **IUI Solutions**
- 🤖 Shipping **RAG chatbots with tool calling** that answer from real data and keep hallucinations in check
- 🔐 Security-minded: **AES encryption, audit logging, HMAC and maker-checker workflows**
- ⚙️ Comfortable across the stack: async APIs, background jobs, real-time updates and CI

---

## 💼 Experience

| Role | Where | When |
|:--|:--|:--|
| **Software Developer** | IUI Solutions | Jul 2026 – Present |
| **Software Developer Intern** | Unicon PLC Automation, Lucknow | Jan 2026 – Jun 2026 |

<details open>
<summary><b>🏥 What I do at IUI Solutions</b></summary>
<br>

**Hospital Information Management System (Backend)** · *Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, Keycloak, MinIO, Docker, pytest*
- Developed **patient registration, identity and emergency-admission modules** for India's public health network as part of a **7-person backend team**.
- Secured patient identity data with **AES encryption and audit logging**; built **patient merge and ID-promotion workflows** with maker-checker approvals and row-level locking; wrote Alembic migrations and pytest suites.

**AI Customer Support Chatbot for Shop Websites (Backend)** · *FastAPI, PostgreSQL, pgvector, RAG, LLM APIs*
- Built a **RAG pipeline** over each shop's content with streaming responses, plus prompt design and grounding rules to keep answers accurate and reduce hallucinations.
- Integrated **tool calling** so the chatbot looks up orders and tells customers their refund status, delivery status and whether an order has shipped, exposed through FastAPI endpoints for embedding on shop websites.

**Hospital Management Platform (Backend)** · *Python, REST APIs, Git*
- Contributed to backend development, including **role-based access control**.

**Chat Application (Frontend)** · *React Native, JavaScript, Vercel v0*
- Built the mobile UI in React Native, defined the theme and design tokens across mobile, web and desktop, and designed a **40-screen interface**.

</details>

<details>
<summary><b>⚡ Previously: Unicon PLC Automation</b></summary>
<br>

**Website, Student Management System & LMS** · *Python, FastAPI, PostgreSQL, React*
- Developed the organization's official website to showcase training programs, with online enquiry and admission forms.
- Built an **admission and student management system** covering lead tracking (CRM), batches, attendance and certificates.
- Set up a **learning management system** with recorded lectures, assignments, quizzes and progress tracking.

</details>

**🎓 Education:** BCA, Manipal University &nbsp;·&nbsp; 2024 – 2027 &nbsp;|&nbsp; Electronics Engineering, Lucknow Polytechnic &nbsp;·&nbsp; 2020 – 2023

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📅 BookIt</h3>
      <p><b>Multi-Tenant Booking & Payments Platform</b><br>A multi-tenant REST API with per-business data isolation.</p>
      <ul>
        <li>JWT auth and <b>role-based access control</b></li>
        <li><b>Double bookings prevented</b> with database constraints and transactions</li>
        <li><b>Idempotent payment webhook</b> handler and Alembic migrations</li>
        <li><b>Celery + Redis</b> for background notifications and caching; <b>WebSockets</b> for real-time updates</li>
        <li>Docker Compose, <b>GitHub Actions CI</b> and pytest tests</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
      </p>
      <a href="https://github.com/Priyanshu141202/bookit">🔗 View repo</a>
    </td>
    <td width="50%" valign="top">
      <h3>📚 DocuMind</h3>
      <p><b>RAG-Based Document & Codebase Q&A Platform</b><br>Ask questions over PDFs, books and codebases, with sources.</p>
      <ul>
        <li>Answers with <b>page-level source citations</b>, streamed via Server-Sent Events</li>
        <li>Async <b>Celery ingestion pipeline</b>: extraction, chunking, embeddings, pgvector storage</li>
        <li>Per-user, <b>JWT-secured document isolation</b> with progress tracking</li>
        <li><b>Codebase analyzer</b> using Python AST parsing, hierarchical summarization and question routing</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
        <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/>
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
      </p>
      <a href="https://github.com/Priyanshu141202/documind">🔗 View repo</a>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Backend & APIs**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E?style=for-the-badge)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![JWT](https://img.shields.io/badge/JWT_/_RBAC-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

**GenAI / LLM**<br>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-8B5CF6?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-0EA5E9?style=for-the-badge)
![AI Agents](https://img.shields.io/badge/AI_Agents-6366F1?style=for-the-badge)
![Tool Calling](https://img.shields.io/badge/Tool_Calling-EC4899?style=for-the-badge)

**Databases & Vector Stores**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

**DevOps & Cloud**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_(learning)-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)

**Security**<br>
`AES Encryption` `HMAC` `Audit Logging` `Maker-Checker Workflows` `JWT Authentication` `Role-Based Access Control`

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Priyanshu141202&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---

<p align="center">
  Open to backend and AI engineering conversations. Reach me on LinkedIn or email.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/priyanshuswarup/"><img src="https://img.shields.io/badge/LinkedIn-Priyanshu_Swarup-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:its.priyanshu404@gmail.com"><img src="https://img.shields.io/badge/Email-its.priyanshu404@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50%:0ea5e9,100%:0f172a&height=110&section=footer" width="100%" alt=""/>
