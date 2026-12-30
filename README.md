<div align="center">

# Hi there, I'm Yassine El Khamlichi
### Software Engineer | Java Spring Boot Specialist | AI & RAG Systems Architect | M.Sc. Software Quality

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yassinelkhamlichi)
[![Email](https://img.shields.io/badge/Email-Contact_Me-red?style=for-the-badge&logo=gmail)](mailto:yassinelkhamlichi98@gmail.com)

<br />

**Backend AI Engineer** specializing in **Java Spring Boot microservices** and **RAG system architecture**.

Built and deployed to production **Qanouni** ([qanouni.online](https://qanouni.online)) — an **8-service AI platform** for Arabic legal document retrieval, from PDF ingestion to vector search to API design.

Strong focus on software quality, testing (**JUnit, Mockito**), and production-ready backend systems.
</div>

---

## Flagship Project — Qanouni: AI-Powered Moroccan Legal Assistant
*Master's Thesis (PFE) · Private Repository · [qanouni.online](https://qanouni.online)*

A full-stack multilingual legal assistant that answers questions about Moroccan law in the language they're asked, with article-level citations, deployed on a VPS as an 8-container production stack.

- **Ingestion:** Built a Docling-based pipeline with a custom bounding-box sorter that restores Arabic right-to-left reading order, plus 7-level legal hierarchy parsing and article-level chunking. Recovered **400/400 Family Code articles** in a 107-page benchmark run, compared with 393 using raw Docling.
- **Search & RAG:** Engineered a **7-phase pipeline**: parsing → chunking → Cohere `embed-multilingual-v3.0` → Qdrant indexing → top-20 retrieval → Cohere `rerank-v5.0-pro` (best 6) → Gemini 3.5 Flash-Lite. Answers are prompted to use only retrieved text, cite sources and decline when context is insufficient.
- **Evaluation:** Achieved **89.16% Recall@1** and **96.39% Recall@6** on 747 synthetic questions (Context Packing with Guided Decoding). Reranking raised Recall@1 from about 83%, with zero fine-tuning.
- **Backend:** Built the Spring Boot 3 orchestration layer: JWT/RBAC with `HttpOnly`, `Secure`, `SameSite` cookies, Google sign-in (OAuth 2.0 / OIDC), email verification, password reset, Flyway, MapStruct and Jakarta Validation. Implemented a Redis daily quota using atomic `INCR`, with refunds for failed requests.
- **Frontend:** Built an Angular 21 and Tailwind CSS 4 interface with RTL layout, dark mode, cited chat, query history, answer flagging and admin re-ingestion/re-embedding.
- **DevOps:** Deployed with Docker Compose (health checks, Docker Secrets, private networks), Nginx with Let's Encrypt TLS and rate limiting, and tagged releases with health-check rollback.

`Java 17` `Spring Boot 3` `OAuth 2.0` `OIDC` `Python` `FastAPI` `LangChain` `Docling` `Qdrant` `Cohere Embed & Rerank` `Gemini` `MySQL` `Redis` `MinIO` `Angular 21` `Tailwind CSS` `Nginx` `Docker`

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
