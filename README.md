<h1 align="center">Hey, I'm Waseem Mushtaq 👋</h1>
<h3 align="center">I build backend AI systems in Python</h3>

<p align="center">
  <a href="https://www.youtube.com/@Mr.WaseemMushtaq" target="_blank">
    <img src="https://img.shields.io/badge/YouTube-%23FF0000.svg?&style=for-the-badge&logo=Youtube&logoColor=white" />
  </a>
  <a href="https://linkedin.com/in/waseemmushtaq045/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://instagram.com/waseem_1302_x/" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-%23E4405F.svg?&style=for-the-badge&logo=instagram&logoColor=white" />
  </a>
</p>

---

## 👨‍💻 About Me

I'm a final-year Computer Science student at Albukhary International University (AIU), Malaysia, graduating in March 2028, on a full scholarship. I came from Pakistan to Malaysia to study, and I build backend AI systems in Python: LLM applications, agents with guardrails, and the evaluation harnesses that measure whether they actually work.

Right now I am interning at Lanturn in Singapore, where my job is to figure out what to automate for accountants and corporate secretaries, then build it. No fixed task list. Just ownership.

**What I do:**
- Backend systems in Python with FastAPI, PostgreSQL and Docker
- LLM systems: RAG, AI agents, and evaluation that measures retrieval, faithfulness and abstention
- Machine learning served through APIs, with drift monitoring after deployment
- Open source contributions to Apache Airflow, pandas, scikit-learn and xarray

---

## 🚀 What I Have Built

### [agent-tool-call-gate](https://github.com/waseem1302-x/agent-tool-call-gate), live on PyPI

AI agents can be talked into doing dangerous things. A poisoned document tells the agent to send money, delete files, or leak secrets, and the agent obeys. I built a deterministic gate that sits between the agent and its tools and checks every tool call before it runs: allow, deny, or ask a human.

- Live on PyPI: `pip install agent-tool-call-gate`, with LangGraph and LangChain integrations
- I attack my own library, measure every fix, and document what still does not work
- Open source, contributions and PRs welcome, good first issues open

### The Next Scholar

Information is a commodity now. A scholarship opens and within hours, everyone knows. The real process starts after that: how to win it. That is the problem I am building for, because winning is the real fight, not finding. Source-first matching with hard eligibility rules, and a citation-first assistant that abstains when it has no evidence. 21 scholarship families verified one by one against official pages. FastAPI, PostgreSQL, React and TypeScript.

### [RAG Eval Harness](https://github.com/waseem1302-x/production-rag-eval-harness)

Most RAG demos break the moment they meet real documents. Instead of building another chatbot, I built the harness that measures one: retrieval quality, faithfulness, and abstention when the documents do not contain the answer. Hybrid BM25 and dense retrieval, chunking chosen by ablation, a cross-encoder tested and honestly rejected when it added latency without gain.

### [Churn Scoring API + Drift Monitor](https://github.com/waseem1302-x/churn-scoring-api-drift-monitor)

A churn model is only useful if it stays true after deployment. Champion model chosen by a 27-configuration sweep, calibrated probabilities served through FastAPI, and a drift monitor watching inputs and predictions for decay. One drift method failed honestly and is documented as a negative result.

---

## 🌍 Open Source

Contributing to Apache Airflow, pandas, scikit-learn and xarray. First external merged PR in Box. Real systems are built in the open, and that is where I learn how production code survives review.

---

## ⚙️ How I Engineer

AI can generate code for a demo. A system that survives reality needs engineering.

- Cost, latency, compute and scale are measured, not assumed
- Fail closed. When the system is unsure, a human decides
- Measure before claiming. If it is not evaluated, it is not done
- Deployment is not the finish line. Watch it drift
- The model is the last thing in the system, not the first. Before it comes the engineering: clean data, safe boundaries, measured quality, controlled cost. That is where systems are won or lost

---

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![SQL](https://img.shields.io/badge/-SQL-4479A1?logo=postgresql&logoColor=white&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white&style=for-the-badge)
![C#](https://img.shields.io/badge/-C%23-512BD4?logo=csharp&logoColor=white&style=for-the-badge)

**Backend**

![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white&style=for-the-badge)
![MCP](https://img.shields.io/badge/-MCP-000000?logo=modelcontextprotocol&logoColor=white&style=for-the-badge)

**Databases**

![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)
![pgvector](https://img.shields.io/badge/-pgvector-336791?logo=postgresql&logoColor=white&style=for-the-badge)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?logo=sqlite&logoColor=white&style=for-the-badge)

**AI and Machine Learning**

*Deep Learning*

![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/-Hugging%20Face-FFD21E?logo=huggingface&logoColor=black&style=for-the-badge)

*Machine Learning*

![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?logo=scikitlearn&logoColor=white&style=for-the-badge)
![XGBoost](https://img.shields.io/badge/-XGBoost-337AB7?logo=xgboost&logoColor=white&style=for-the-badge)
![Pandas](https://img.shields.io/badge/-Pandas-150458?logo=pandas&logoColor=white&style=for-the-badge)
![NumPy](https://img.shields.io/badge/-NumPy-013243?logo=numpy&logoColor=white&style=for-the-badge)

*LLM Systems*

![LangGraph](https://img.shields.io/badge/-LangGraph-1C3C3C?logo=langgraph&logoColor=white&style=for-the-badge)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?logo=langchain&logoColor=white&style=for-the-badge)
![FAISS](https://img.shields.io/badge/-FAISS-0096FF?logo=meta&logoColor=white&style=for-the-badge)

**Cloud and Infrastructure**

![Azure](https://img.shields.io/badge/-Azure-0078D4?logo=microsoftazure&logoColor=white&style=for-the-badge)
![Azure OpenAI](https://img.shields.io/badge/-Azure%20OpenAI-0078D4?logo=microsoftazure&logoColor=white&style=for-the-badge)
![Azure AI Foundry](https://img.shields.io/badge/-Azure%20AI%20Foundry-0078D4?logo=microsoftazure&logoColor=white&style=for-the-badge)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![Linux](https://img.shields.io/badge/-Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge)

**Tools**

![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white&style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge)
![pytest](https://img.shields.io/badge/-pytest-0A9EDC?logo=pytest&logoColor=white&style=for-the-badge)

**Frontend**

![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black&style=for-the-badge)

---

## 🏆 Experience and Recognition

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="experience-timeline-v4-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="experience-timeline-v4-light.svg">
  <img alt="Experience timeline" src="experience-timeline-v4-light.svg">
</picture>

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=waseem1302-x&show_icons=true&theme=default&hide_border=false&count_private=true&include_all_commits=true" height="165" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=waseem1302-x&layout=compact&theme=default&hide_border=false&count_private=true" height="165" alt="Most Used Languages" />
</p>

<p align="center">
  <img src="https://gitshine.com/graph?username=waseem1302-x&theme=github-compact&hide_border=true" alt="Contribution Activity Graph" />
</p>

<p align="center">
  <img src="https://gitshine.com/trophy?username=waseem1302-x&theme=flat&no-frame=true&column=6" alt="GitHub Trophies" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="contributions-2026-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="contributions-2026-light.svg">
    <img alt="2026 Contribution Graph" src="contributions-2026-light.svg">
  </picture>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=waseem1302-x&theme=default&hide_border=false" alt="GitHub Streak" />
</p>

---

## 📬 Let's Connect

- 📧 Email: [waseemmushtaq045@gmail.com](mailto:waseemmushtaq045@gmail.com)
- 💼 LinkedIn: [waseemmushtaq045](https://www.linkedin.com/in/waseemmushtaq045/)
- ▶️ YouTube: [@Mr.WaseemMushtaq](https://www.youtube.com/@Mr.WaseemMushtaq)

---

<p align="center">
  <i>"Not just code that works, systems that last."</i>
</p>

<p align="center">
  <b>Remote now, in person from July 2027. Graduating March 2028.</b>
</p>
