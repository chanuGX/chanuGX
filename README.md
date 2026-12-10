## Chanupa Gurusinghe

```console
$ whoami
chanupa  ·  CSE undergraduate @ University of Moratuwa  ·  Data Science & Engineering

$ ls ~/focus
web/  data-engineering/  applied-ml/

$ git log --oneline -1 -- projects/
✓ VoxLIT: interpretability workbench for voice & audio models (shipped)
```

I build software end to end: the interface people use, the data pipeline underneath it, and the model or query that makes it useful. I like problems where those three layers have to agree with each other.

[LinkedIn](https://www.linkedin.com/in/chanupa-gurusinghe/) · [Email](mailto:chanupag.23@cse.mrt.ac.lk) · [arXiv](https://arxiv.org/abs/2606.28190)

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

### How the stack fits together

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

<sub>Languages: Python · TypeScript · JavaScript · SQL</sub>
