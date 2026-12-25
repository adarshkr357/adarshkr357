<h1 align="center">Hey there, I'm Adarsh Kumar 👋</h1>
<p align="center">
  <strong>Software Engineer Trainee @ eMudhra Limited · B.Tech CSE '27 @ Dronacharya College of Engineering</strong><br />
  Java · Spring Boot · Python · Node.js · Linux (RHEL) · Redis · PostgreSQL · Distributed Systems
</p>

<p align="center">
  <a href="https://adarshkr357.github.io/"><img src="https://img.shields.io/badge/Portfolio-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/adarshkr357/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/adarshkr357"><img src="https://img.shields.io/badge/LeetCode-200%2B_Solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://t.me/adarshkr357"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="mailto:adarshkr357@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### Experience

**Software Engineer Trainee, Technology Solutions Group — eMudhra Limited** *(Jul 2026 – Present · New Delhi)*
- Deployed **5 security and PKI systems** (Certificate Authority, Registration Authority, MFA Server, Certificate Lifecycle, and PAM/SSO) on **RHEL Linux** with **Apache Tomcat 9/10.1** and **Java 21**.
- Configured Tomcat `setenv.sh` scripts (JVM heap sizing & Java 21 reflection flags), **X.509 TrustStores/Keystores**, CRL paths, and encrypted database credentials.
- Administered **MySQL 8** and **PostgreSQL 16** (SQL schema imports, `pg_hba.conf` access rules, Hibernate table creation).
- Tested **Java / Spring Boot REST APIs** for the digital signature gateway, ran UAT across PAN & Aadhaar signing flows, and configured **Cloudflare Tunnels** for webhook testing.

---

### Research & Open-Source Bug Reports

- **FAER Scholar Award 2026–27 (*Anukrama*):** Built a deterministic simulation-testing framework for detecting and repairing silent data loss in offline-first sync libraries using PCT(*d*) scheduling, delta-debugging minimisation, Hybrid Logical Clocks, and watermark-gated tombstone GC.
- **Upstream library bug reports filed with standalone reproducers:**
  - [`pubkey/rxdb#10337`](https://github.com/pubkey/rxdb/issues/10337) — Permanent divergence when a concurrent pull skips a newer write before an unconflicted push ACK
  - [`pubkey/rxdb#10338`](https://github.com/pubkey/rxdb/issues/10338) — `metaDocument.isResolvedConflict` `_rev` mismatch suppressing post-conflict push
  - [`apache/pouchdb#9307`](https://github.com/apache/pouchdb/issues/9307) — Zombie `finishBatch()` skipping checkpoints after a transient pipelined `changes()` failure · **fix PR [`#9311`](https://github.com/apache/pouchdb/pull/9311)**
  - [`automerge/automerge#1745`](https://github.com/automerge/automerge/issues/1745#issuecomment-8059385642) — `3.5.0` plain `Text` `"DS"` splice corruption & `3w1d` batch diff findings (verified fixed in `3.6.0`)

---

### Featured Projects

| Project | Stack & Highlights |
|---|---|
| **[Distributed In-Memory Cache](https://github.com/adarshkr357/distributed-cache)** | **Java, MySQL, React, REST API** — O(1) LRU cache (custom doubly linked list + hash map), TTL expiration, MySQL persistence across restarts, and hit/miss dashboard |
| **[GatePilot — API Gateway](https://github.com/adarshkr357/gatepilot)** | **Node.js, Express, Redis, PostgreSQL, Jest** — Reverse-proxy gateway with SHA-256 API-key auth, Redis rate limiting (HTTP 429 + headers), request logging & unit tests |
| **[ScrapeForge](https://github.com/adarshkr357/ScrapeForge)** | **Python, Redis, MongoDB, Docker** — Async web scraper with Redis retry queues, delay/user-agent rotation, and structured MongoDB storage |
| **[causalite](https://github.com/adarshkr357/causalite)** | **Node.js, SQLite** — Offline-first sync prototype with deterministic LWW conflict resolution and central sync server |
| **[DevInnovators Open Forum](https://github.com/adarshkr357/DevInnovators-Open-Forum-Platform)** | **Express.js, PostgreSQL, HTML/CSS/JS** — Full-stack community forum serving 100+ users with automated moderation |
| **[Dev-Automators Telegram Bot](https://github.com/adarshkr357/Dev-Automators-Telegram-Bot)** | **Python** — Community bot with image-to-PDF scanning and GitHub user-info lookup |

---

### Technical Skills

**Languages**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Backend, Databases & Caching**  
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Platforms, Tools & Testing**  
![RHEL Linux](https://img.shields.io/badge/RHEL_Linux-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Apache Tomcat](https://img.shields.io/badge/Apache_Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Cloudflare Tunnels](https://img.shields.io/badge/Cloudflare_Tunnels-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

---

### Honors, Certifications & Leadership
- **GATE 2026 Qualified (CS & IT)** — Score: **334** (cleared in 3rd year)
- **FAER Scholar Award 2026–27** — Offline-first sync silent data-loss detection & repair (*Anukrama*)
- **LeetCode** — **200+ problems solved** in Java ([leetcode.com/u/adarshkr357](https://leetcode.com/u/adarshkr357))
- **NPTEL Elite Gold (90%)** — *The Joy of Computing using Python*, IIT Madras
- **Lead, DevInnovators Club** — Dronacharya College of Engineering, Gurugram; organized student workshops on Git, Java, and web development (**300+ members**, **50+ first-time open-source commits** via [`DevInnovators-FirstOpenSourceCommit`](https://github.com/adarshkr357/DevInnovators-FirstOpenSourceCommit))

---

### GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=adarshkr357&layout=compact&theme=transparent&hide_border=true" alt="Top Languages" />
</p>

---

### Reach Out
Open to **SDE / Backend Engineering** roles and systems collaborations — reach me at **[adarshkr357@gmail.com](mailto:adarshkr357@gmail.com)** or [LinkedIn](https://www.linkedin.com/in/adarshkr357/).
