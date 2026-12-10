<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Chanupa Gurusinghe · Data Science & Engineering · University of Moratuwa" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/chanupa-gurusinghe/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-chanupa--gurusinghe-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:chanupag.23@cse.mrt.ac.lk"><img alt="Email" src="https://img.shields.io/badge/Email-chanupag.23%40cse.mrt.ac.lk-30363d?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjIiIHk9IjQiIHdpZHRoPSIyMCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJtMjIgNy0xMCA2TDIgNyIvPjwvc3ZnPg%3D%3D"></a>
  <a href="https://arxiv.org/abs/2606.28190"><img alt="arXiv" src="https://img.shields.io/badge/arXiv-2606.28190-B31B1B?style=flat-square&logo=arxiv&logoColor=white"></a>
</p>

I build software end to end: the interface people use, the data pipeline underneath it, and the model or query that makes it useful. I like problems where those three layers have to agree with each other. Most recently I shipped **[VoxLIT](https://github.com/chanuGX/VoxLIT)**, an interpretability workbench for voice and audio models.

### Selected work

- **[VoxLIT](https://github.com/chanuGX/VoxLIT)**: Web-based interpretability workbench for voice and audio models. Built the homepage and all five task pages on a shared, reusable layout.
  <br><sub>React 18 · TypeScript · Vite · Tailwind CSS · FastAPI · Redis</sub>
- **[FreightWise](https://github.com/chanuGX/FreightWise)**: Logistics and supply chain platform with rail and road freight integration. Owned the relational database: normalized schema, stored procedures, triggers and views.
  <br><sub>MySQL · React · FastAPI</sub>
- **[Healthcare Monitoring: D2 Data & Intelligence](https://github.com/Healthcare-Monitoring-System/d2-data-intelligence)**: Data service for a real-time patient monitoring platform. A Kafka worker consumes raw vitals, scores them and publishes alerts downstream.
  <br><sub>Python · Apache Kafka · PyTorch · Docker</sub>
- **[MedBridge-AI](https://github.com/chanuGX/MedBridge-AI)**: Multi-agent healthcare assistant built in a 12-hour hackathon. Built a three-agent specialist panel and the moderator that reconciles their opinions into one report.
  <br><sub>Python · CrewAI · Gemini · Streamlit</sub>
- **[Sri Lanka Emigration & Remittances](https://github.com/chanuGX/Sri-Lanka-Emigrant-Remittance-Analysis)**: Harmonized 384-month dataset (1994–2025) on labor emigration and inward remittances, with exploratory analysis and hypothesis testing.
  <br><sub>pandas · NumPy · SciPy · statsmodels · Jupyter</sub>

### Publication

- **The Remittance Blueprint: Data-Driven Intelligence for Sri Lanka**. Co-author. An analysis of 32 years of Sri Lankan migration and remittance data. [arXiv:2606.28190](https://arxiv.org/abs/2606.28190)

### Toolbox

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cts%2Cjs%2Creact%2Cvite%2Ctailwind%2Cfastapi%2Cmysql%2Credis%2Ckafka%2Cdocker%2Cpytorch%2Cgit&theme=dark">
    <img alt="Python, TypeScript, JavaScript, React, Vite, Tailwind CSS, FastAPI, MySQL, Redis, Kafka, Docker, PyTorch, Git" src="https://skillicons.dev/icons?i=py%2Cts%2Cjs%2Creact%2Cvite%2Ctailwind%2Cfastapi%2Cmysql%2Credis%2Ckafka%2Cdocker%2Cpytorch%2Cgit&theme=light">
  </picture>
</p>

How those pieces connect in the systems I build:

```mermaid
flowchart LR
  UI["<b>Interface</b><br/>React · Vite<br/>TypeScript<br/>Tailwind"]
  API["<b>Services</b><br/>FastAPI<br/>Redis"]
  STREAM["<b>Streams</b><br/>Apache Kafka<br/>Docker"]
  DATA["<b>Data</b><br/>MySQL · pandas<br/>NumPy · SciPy"]
  ML["<b>Models</b><br/>PyTorch<br/>CrewAI<br/>statsmodels"]

  UI -->|requests| API
  API -->|queries| DATA
  DATA -->|features| ML
  STREAM -->|events| ML
  ML -->|predictions| API
```

### Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanuGX/chanuGX/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/chanuGX/chanuGX/output/github-snake.svg">
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/chanuGX/chanuGX/output/github-snake.svg" width="100%">
</picture>
