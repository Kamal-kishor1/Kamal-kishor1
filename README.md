<div align="center">

<img src="profile_2.png" width="450"/>

<h1 align="center">Hi 👋 I'm Kamal Kishor</h1>

<p align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=800&color=00F7FF&center=true&vCenter=true&width=700&lines=Software+Engineer+%C2%B7+Backend+%C2%B7+AI%2FML;FastAPI+%C2%B7+PostgreSQL+%C2%B7+Docker+%C2%B7+AWS+EC2;Agentic+RAG+%C2%B7+LangGraph+%C2%B7+Computer+Vision+%C2%B7+NLP;Embedded+Systems+%C2%B7+ESP32+%C2%B7+LoRa+%C2%B7+Raspberry+Pi" /></a>
</p>

<p align="center">
  <a href="https://my-portfolio-john-ea11.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-my--portfolio-00F7FF?style=for-the-badge&logo=vercel&logoColor=black" /></a>
  <a href="https://www.linkedin.com/in/kamal-kishor-47b63a258/"><img src="https://img.shields.io/badge/LinkedIn-Kamal%20Kishor-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:kamalpandey12345coc@gmail.com"><img src="https://img.shields.io/badge/Email-kamalpandey12345coc@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Uttarakhand-India-2ecc71?style=for-the-badge&logo=googlemaps&logoColor=white" />
</p>

</div>

---

### About me

I'm an Electronics & Communication Engineering graduate (THDC-IHET, 2026) who builds backend systems, AI/ML applications and embedded products. I like taking an idea all the way to a deployed system: the API, the UI, the containers, the release, and keeping it running afterward.

At Telite Systems I helped build a multi-tenant Learning Management System designed for 5,000–10,000 users. Outside work, I build agentic RAG systems, computer-vision robots and LoRa mesh networks.

---

### Experience

Software Engineering Intern at Telite Systems Pvt Ltd (Feb 2026 – Jul 2026)

- Built core features of a multi-tenant LMS for company and college organizations, in a 4-person team moving from a Moodle prototype to a custom platform
- Developed 15+ FastAPI / PostgreSQL REST endpoints (courses, quizzes, enrolments, assignments, gradebook, notifications, admin) and responsive React UI components
- Implemented JWT auth with role-based, organization-scoped permissions, and isolated tenants through `org_id` and PostgreSQL row-level security
- Containerized the platform with Docker Compose (8 services across dev, production and observability setups)
- Deployed to AWS EC2 over SSH with an Nginx-fronted frontend, and fixed GitHub Actions CI/CD failures

---

### What I'm building now

Enterprise Agentic RAG ([repo](https://github.com/Kamal-kishor1/Enterprise-agentic-rag), [live demo](https://agentic-rag-duevwyskduagcdkqhi6gqj.streamlit.app/)) is deployed, and I'm still working on it.

- A LangGraph *Planner → Retriever → Responder* state machine with conversation memory checkpointed in PostgreSQL, served through FastAPI with a Streamlit UI that shows agent reasoning and sources
- Retrieval runs in two stages: Gemini 3072-dim dense embeddings and BM25 sparse vectors are merged in Qdrant with Reciprocal Rank Fusion (top 15), then a FlashRank cross-encoder reranks them to the top 5
- Answers stream over SSE. A LiteLLM gateway fails over from Groq gpt-oss-120b to gpt-oss-20b, Redis serves repeat queries from cache, and Llama Prompt Guard and PII redaction screen requests
- The stack runs on Streamlit Community Cloud (UI), Render (FastAPI), Neon (PostgreSQL), Upstash (Redis) and Qdrant Cloud (vectors), with retry/backoff and Logfire tracing
- RAGAS scores of 0.95 for faithfulness, context recall and answer relevance, and a Locust load test with 50 concurrent users and 0 failures
- Ingestion handles PDF, HTML, DOCX, PPTX and TXT, with chunking and batched embedding

---

### Featured projects

| Project | What it is | Stack |
|---|---|---|
| [Enterprise Agentic RAG](https://github.com/Kamal-kishor1/Enterprise-agentic-rag) | Agentic RAG platform with hybrid retrieval (dense + BM25 via RRF), FlashRank reranking, SSE streaming, a LiteLLM failover gateway and Redis caching ([live demo](https://agentic-rag-duevwyskduagcdkqhi6gqj.streamlit.app/)) | LangGraph, FastAPI, Qdrant, LiteLLM, Redis, PostgreSQL, Docker, Streamlit |
| [AI Interview Platform](https://github.com/Kamal-kishor1/AI-Interview-Platform) | Interview practice platform that uses AI | Python |
| [Self-Healing Mesh Network](https://github.com/Kamal-kishor1/Self_Healing_Mesh_Communication) | B.Tech major project: solar-powered LoRa mesh with Dijkstra-based self-healing routing, AES-128 encrypted telemetry and a real-time dashboard | ESP32, LoRa, C++, Flask |
| [RoboVision](https://github.com/Kamal-kishor1/RoboVision) | Autonomous vehicle (Laptop / Raspberry Pi) with YOLOv8 object detection and obstacle avoidance | Python, Arduino, YOLOv8 |
| [Agro Bot (Project Samarth)](https://github.com/Kamal-kishor1/agro_bot) | Bharat Digital Fellowship 2026 (Data Science) challenge: a prototype Q&A chat interface that answers natural-language questions about India's agricultural economy and climate patterns using live data from the data.gov.in portal | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Supabase Edge Functions |
| [n8n Automation](https://github.com/Kamal-kishor1/n8n-aotumation) | Production-style automation workflow built with n8n | n8n |
| [My Portfolio](https://github.com/Kamal-kishor1/My-Portfolio) | Personal portfolio website ([live](https://my-portfolio-john-ea11.vercel.app/)) | React, TypeScript, Tailwind CSS |

Learning labs: [Computer Vision](https://github.com/Kamal-kishor1/Computer-Vision) · [Natural Language Processing](https://github.com/Kamal-kishor1/Natural-Language-Processing) · [Python Projects](https://github.com/Kamal-kishor1/Python_Projects)

---

### Tech stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)

**Backend**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

**GenAI & ML**  
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Frontend**  
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**DevOps & Cloud**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS%20EC2-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

**Embedded & Automation**  
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

---

### Education

B.Tech in Electronics & Communication Engineering, THDC Institute of Hydropower Engineering and Technology (VMSB Uttarakhand Technical University), 2022 – 2026

### Highlights

- Led a 5-day, 40-hour AR/VR workshop for 30 participants as Digital Media Club Coordinator
- Participant in the Bharat Digital Fellowship 2026 Cohort (Data Science), where I built *Project Samarth*, a Q&A system over live government data from data.gov.in
- Participant in Smart India Hackathon 2025 (Internal Round)
- Certifications in Machine Learning, NLP, Computer Vision and IoT (Udemy, Analytics Vidhya, YHills, Digital Adda)

---

### GitHub at a glance

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Kamal-kishor1&theme=tokyonight" alt="Profile Details" />

<br/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Kamal-kishor1&theme=tokyonight" alt="Repos per Language" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Kamal-kishor1&theme=tokyonight" alt="Most Commit Language" />

<br/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Kamal-kishor1&theme=tokyonight" alt="Stats" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Kamal-kishor1&theme=tokyonight&utcOffset=5.5" alt="Productive Time" />

</div>

---

### Streak

<p align="center">
  <a href="https://git.io/streak-stats"><img src="https://streak-stats.demolab.com?user=Kamal-kishor1&theme=tokyonight&hide_border=true&ring=00F7FF&fire=00F7FF&currStreakLabel=00F7FF" alt="GitHub Streak" /></a>
</p>

---

### Currently exploring

- Agentic RAG and LLM evaluation
- Production backends: multi-tenancy, observability, CI/CD
- Real-time vision systems and lightweight NLP models
- Embedded AI and edge deployment

---

### Connect

<p align="center">
  <a href="https://my-portfolio-john-ea11.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=vercel"/></a>
  <a href="https://www.linkedin.com/in/kamal-kishor-47b63a258/"><img src="https://img.shields.io/badge/LinkedIn-111111?style=for-the-badge&logo=linkedin"/></a>
  <a href="mailto:kamalpandey12345coc@gmail.com"><img src="https://img.shields.io/badge/Email-111111?style=for-the-badge&logo=gmail"/></a>
</p>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:2C5364&height=120&section=footer"/>

</div>
