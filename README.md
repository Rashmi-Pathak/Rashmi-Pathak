# Hi, I'm Rashmi Pathak 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/rashmi-pathak-3a1a77240)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rashmi-Pathak)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rashmipathak2006@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://rashmi-pathak-kappa.vercel.app/).

I'm a third-year **B.Tech Information Technology student** at the Xavier Institute of Engineering, Mumbai. I enjoy transforming ideas into deployed, practical products across **machine learning, full-stack development, AI systems, fintech, and data engineering**.

I work across the complete development lifecycle—from building ML pipelines and RAG systems to developing real-time dashboards and scalable web applications.

---

## 🛠️ Technical Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Web and Backend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Machine Learning and AI**

- Scikit-learn, XGBoost, LightGBM, Statsmodels
- Anomaly detection and time-series forecasting
- RAG pipelines and vector search
- OpenAI, Gemini, Groq, and LLaMA integrations
- SHAP-based model explainability
- Bayesian risk quantification
- C2PA media provenance and cryptographic signing

**Data and Tools**

- Pandas, NumPy, Matplotlib
- PostgreSQL and pgvector
- Highcharts
- Google Apps Script
- Git, GitHub, REST APIs
- Data cleaning, visualization, and engineering
- Data Structures and Algorithms

---

## 🚀 Featured Projects

### 🔐 Veridex — AI Media Provenance Recovery

An open-source server designed to recover provenance information from AI-generated media whose C2PA metadata has been stripped.

- Uses **TrustMark** watermark verification and **PDQ perceptual hashing** to identify media and recover provenance matches.
- Builds a high-performance **pgvector HNSW index** for similarity search across PostgreSQL.
- Signs recovered manifests using **Ed25519/COSE**.
- Records signed provenance events in a **Merkle transparency log** stored on Backblaze B2.
- Designed to support media authentication and tamper-evident provenance verification.

**Tech:** Python, PostgreSQL, pgvector, C2PA, TrustMark, PDQ, Ed25519, COSE, Backblaze B2

[![GitHub](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rashmi-Pathak/Veridex)
[![Live Project](https://img.shields.io/badge/Live_Project-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://veridex-ruddy-xi.vercel.app/)
[![API](https://img.shields.io/badge/API-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://veridex-api-ubvc.onrender.com)

---

### 📈 Investra — Stock Market Learning Platform

A stock-market learning and simulation platform that helps users understand investing through interactive scenarios and real-life financial constraints.

- Trading simulator based on a user's real-life salary and monthly SIP.
- Supports switching between **four different broker-terminal user interfaces**.
- Includes **350 case studies distributed across seven learning labs**.
- Features a voice-enabled AI mentor for learning and guidance.
- Performs pre-trade risk checks before executing simulated trades.
- Interactive market and portfolio visualizations built with Highcharts.

**Tech:** Next.js, TypeScript, Highcharts, AI integration

[![GitHub](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rashmi-Pathak/Investra)
[![Live Project](https://img.shields.io/badge/Live_Project-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://investra-ruby.vercel.app/)

---

### 🧠 Aegis — AI Business Risk and Decision Intelligence

A decision-intelligence platform that combines anomaly detection, forecasting, risk quantification, and executive reporting.

- Uses Isolation Forest for anomaly detection.
- Generates **30, 60, 90, and 180-day ensemble forecasts**.
- Combines LightGBM and SARIMAX models.
- Provides 95% confidence intervals for forecasting results.
- Applies Bayesian methods to quantify business risk.
- Presents insights through an executive command-center dashboard.

**Tech:** Python, FastAPI, LightGBM, SARIMAX, Statsmodels, Isolation Forest

[![GitHub](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rashmi-Pathak/Aegis)
[![Live Project](https://img.shields.io/badge/Live_Project-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://aegis-xi-coral.vercel.app/)

---

### 🛡️ FraudShield AI — Real-Time Fraud Detection

A real-time fraud detection system that analyzes transaction activity and provides explainable alerts for faster investigation.

- Uses an ensemble of XGBoost, Random Forest, and Isolation Forest models.
- Processes fraud signals through a streaming detection pipeline.
- Applies SHAP to explain model predictions.
- Provides interpretable indicators for alert investigation.
- Helps analysts understand why a transaction was flagged.

**Tech:** Python, FastAPI, XGBoost, Random Forest, Isolation Forest, SHAP

[![GitHub](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rashmi-Pathak/Fraud-Shield-)
[![Live Project](https://img.shields.io/badge/Live_Project-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://fraud-shield-beta.vercel.app/)

---

### 📋 FlowGrid — Project Management App

A multi-tenant project management application that supports collaborative planning and real-world team workflows.

- Drag-and-drop Kanban boards.
- Real-time team messaging.
- Multi-tenant workspace architecture.
- Light and dark themes.
- Supabase-based data storage and authentication.
- Responsive project and task management interface.

**Tech:** Next.js, TypeScript, Supabase, Real-time APIs

[![GitHub](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rashmi-Pathak/FlowGrid)
[![Live Project](https://img.shields.io/badge/Live_Project-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://flowgrid-gules.vercel.app/)

---

### 🎧 SupportDesk CRM — Support and Order Management

A CRM platform built to manage support requests and orders across multiple normalized Google Sheets datasets.

- Integrates **14 normalized Google Sheets**.
- Implements role-based access control.
- Provides structured support and order management.
- Uses LLaMA 3.3 as an AI copilot.
- Performs sentiment scoring on customer messages.
- Generates contextual reply drafts to improve response speed.

**Tech:** Next.js, Google Apps Script, Google Sheets, LLaMA 3.3, AI integration

[![GitHub](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rashmi-Pathak/SupportDesk)
[![Live Project](https://img.shields.io/badge/Live_Project-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://support-desk-beta.vercel.app/)

---

## 💼 Experience

### Data Analyst Intern — Bluestock

**May 2026 – July 2026**

- Completed a two-month internship focused on data analysis fundamentals and real-world datasets.
- Cleaned, processed, analyzed, and visualized data for practical analytical tasks.
- Used structured datasets to extract insights and communicate findings.
- Strengthened skills in data handling, analytical tools, and collaborative working.
- Applied mentoring and feedback to improve analytical workflows.

---

## 🏆 Achievements

- 🥇 Winner — Code-a-thon Hackathon
- 🏅 Finalist — AlgorithmX Hackathon
- 🛡️ Certified knowledge in Ethical Hacking and Cyber Defense
  - Penetration testing
  - Vulnerability assessment
  - Kali Linux

---

## 🎓 Education

**Bachelor of Technology — Information Technology**  
Xavier Institute of Engineering, Mumbai  
**2024 – 2028**

---

## 🌱 Currently Exploring

- AI-driven applications and intelligent agents
- RAG systems and retrieval infrastructure
- Real-time fraud and anomaly detection
- Financial technology and quantitative systems
- Media provenance and content authenticity
- Scalable full-stack architecture
- ML model deployment and explainability

---

## 📫 Let's Connect

- **LinkedIn:** [linkedin.com/in/rashmi-pathak-3a1a77240](https://linkedin.com/in/rashmi-pathak-3a1a77240)
- **GitHub:** [github.com/Rashmi-Pathak](https://github.com/Rashmi-Pathak)
- **Email:** [rashmipathak2006@gmail.com](mailto:rashmipathak2006@gmail.com)

---

> I enjoy building systems that combine thoughtful engineering, useful AI, and polished user experiences.
