<div align="center">

# Hi there, I'm Yassine El Khamlichi
### Software Engineer | Java Spring Boot Specialist | AI & RAG Systems Architect | M.Sc. Software Quality

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yassinelkhamlichi)
[![Email](https://img.shields.io/badge/Email-Contact_Me-red?style=for-the-badge&logo=gmail)](mailto:yassinelkhamlichi98@gmail.com)

<br />

**Backend AI Engineer** specializing in **Java Spring Boot microservices** and **RAG system architecture**.
Built **Qanouni**, a 7-service AI platform for Arabic legal document retrieval — from PDF ingestion to vector search to API design.
Strong focus on software quality, testing (JUnit, Mockito), and production-ready backend systems.
</div>

---

## Flagship Project — Qanouni: AI-Powered Moroccan Legal Assistant
*Master's Thesis (PFE) · Private Repository*

A full-stack, 7-service microservices platform for querying Moroccan legislation in natural language (Arabic).

- **Search & RAG:** Engineered a **7-phase RAG pipeline**: PDF ingestion (Docling) → hierarchical chunking with Arabic heading classification → multilingual embedding (Cohere `embed-multilingual-v3.0`) → vector indexing (Qdrant) → answer generation (Gemini 3.5 Flash). Used prompt engineering to ground answers in retrieved articles, cite sources, and strictly refuse to guess when information is missing.
- **Metrics:** Achieved **94.77% Recall@6** and **82.32% Recall@1** on a 750-pair synthetic evaluation set (generated via Context Packing with Guided Decoding) with **zero fine-tuning**.
- **Backend:** Built the Spring Boot 3 orchestration layer: JWT/RBAC auth, **Google sign-in (OAuth 2.0 / OIDC)** with a dual-token flow (refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie), Flyway schema migrations, MapStruct DTOs + Jakarta Validation. Engineered a thread-safe, Redis-backed per-user quota system using atomic `INCR` operations to prevent race conditions.
- **Infra:** Containerized all 7 services with Docker Compose (health-check dependencies, Docker Secrets, isolated service networking) and self-hosted the full stack on a local network (ready for public deployment).
- **Frontend:** Built the **Angular 21** frontend with RTL Arabic layout, a conversational chat interface, admin document management, and an answer-flagging system for human-in-the-loop review.

`Java 17` `Spring Boot 3` `OAuth 2.0` `OIDC` `Python` `FastAPI` `LangChain` `Qdrant` `Cohere` `Gemini` `MySQL` `Redis` `MinIO` `Angular` `Docker`

---

## Technical Skills

| **Backend & AI Engineering** | **Frontend & Web** | **Data, Infra & DevOps** |
| :--- | :--- | :--- |
| <img src="https://skillicons.dev/icons?i=java,spring,hibernate,python,fastapi,maven,idea" /> | <img src="https://skillicons.dev/icons?i=html,css,bootstrap,react,tailwind,vite" /> | <img src="https://skillicons.dev/icons?i=mysql,redis,mongodb,docker,git,github,linux,nginx,postman" /> |

**AI / LLM Engineering:** <br />
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-FF6F00?style=for-the-badge&logo=apachespark&logoColor=white)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-412991?style=for-the-badge&logo=openai&logoColor=white)
![Cohere](https://img.shields.io/badge/Cohere-394EFF?style=for-the-badge&logo=cohere&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-FF6F00?style=for-the-badge&logo=qdrant&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-121212?style=for-the-badge&logo=chromadb&logoColor=white)
![Docling](https://img.shields.io/badge/Docling-0056D2?style=for-the-badge&logo=ibm&logoColor=white)<br />

**Testing & Quality:** <br />
![JUnit5](https://img.shields.io/badge/JUnit5-C21325?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge&logo=mockito&logoColor=white)
![MockMvc](https://img.shields.io/badge/MockMvc-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Jakarta Validation](https://img.shields.io/badge/Jakarta_Validation-FF6C37?style=for-the-badge&logo=java&logoColor=white)
<br />

---

## Featured Projects

| Project | Key Tech & Features |
| :--- | :--- |
| [**E-Commerce REST API**](https://github.com/yassin-elkhamlichi/Spring-Boot-with-Rest-Api-) | **Spring Boot 3, Spring Security, Hibernate, Flyway, Docker, Railway**. <br> Modular DDD architecture for long-term scalability; resolved N+1 query bottlenecks with `@EntityGraph`; JWT/RBAC-secured endpoints; deployed to Railway. |
| [**Sports Club Management System**](https://github.com/yassin-elkhamlichi/Sports-club-management-system) | **Spring Boot 3, JPA, MySQL, Docker, Flyway, OAuth2.0, MapStruct, JUnit 5, Mockito, MockMvc**. <br> End-to-end management of members, coaches, matches, and subscriptions, with QR-based ticketing and attendance tracking. Google login via OpenID Connect, cookie-based refresh tokens, and Docker Secrets for credentials. 100% service-layer test coverage. |
| [**Enterprise Order System**](https://github.com/yassin-elkhamlichi/JEE-Project) | **Java EE, MVC, DAO, JSP, Hibernate**. <br> Architected an MVC application with the DAO pattern and Hibernate ORM for strict decoupling, managing complex entity relationships and transaction handling. |
| [**School Management System**](https://github.com/yassin-elkhamlichi/School-management-with-GUI-use-tkinter) | **Python, Tkinter, SQLite**. <br> Desktop automation tool featuring data export/import and administrative dashboards. |
| [**Medical Cabinet Suite**](https://github.com/yassin-elkhamlichi/Cabinet_Doctor_with_Swing) | **Java Swing, JDBC**. <br> Patient management system demonstrating legacy UI maintenance and CRUD logic. |
| [**Restaurant Reservation**](https://github.com/yassin-elkhamlichi/Restoran) | **PHP, MySQL**. <br> Full-stack web app for table booking and staff role management. |

---

## GitHub Analytics

<div align="center">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yassin-elkhamlichi&theme=radical" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=yassin-elkhamlichi&theme=radical" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=yassin-elkhamlichi&theme=radical" />
</div>

---

## Education

* **Master's in Software Quality** (2024 – 2026) – *Abdelmalek Essaâdi University, Faculty of Science, Tetouan*
* **Bachelor's in Mathematics & Computer Science** (2024) – *Abdelmalek Essaâdi University*

## Languages

Arabic (Native) · English (Professional Working Proficiency) · French (Technical Proficiency)

---

<div align="center">

*"Code is like humor. When you have to explain it, it's bad."*

</div>
