# Bolt Eligibility Engine

The **Bolt Eligibility Engine** is a high-performance, Native AOT microservice that evaluates whether a provider can work a specific shift or assignment. It is a core component of the **Bolt Platform** and powers real-time scheduling decisions for applications such as **5280Shift**.

This service implements the full eligibility decision pipeline, combining compliance rules, credential checks, scheduling constraints, travel feasibility, provider preferences, fairness scoring, and more.

---

## 🧠 Purpose

To determine — quickly, consistently, and safely — **who is allowed**, **who is recommended**, and **who is not allowed** to work any given shift.

This service performs two major functions:

1. **Hard Constraint Evaluation (FART)**  
   Determines if a provider is *eligible at all*. If any hard rule fails → the answer is **NO**.

2. **Soft Constraint Scoring (FORMULA)**  
   Ranks eligible providers based on preference, fairness, continuity, templates, and optimization logic.

The result is a structured eligibility response used by:
- Scheduling UI
- Auto-assignment engine
- Coverage request workflows
- Analytics & forecasting
- AI-powered scheduling tools

---

## 🚀 Architecture Overview

The Eligibility Engine is built as a **.NET 10 Native AOT microservice** for maximum performance, minimal memory footprint, and instant horizontal scaling in container environments.

Key features:
- **Minimal APIs**
- **Native AOT compilation** for ultra-fast cold starts
- **Stateless design**
- **Docker-first architecture**
- **OpenAPI support**
- **Deterministic rule evaluation pipeline**
- **Optimized for Azure Container Apps**

This service can evaluate thousands of provider–shift pairs per second.

---

## 🔧 Technology Stack

- **.NET 10** (Native AOT)
- **Minimal API architecture**
- **Docker / Linux containers**
- **OpenAPI (Swagger)**
- **Redis (optional) for caching provider profiles**
- **C#** for rule evaluation, scoring, and data ingestion

---

## 🧩 Eligibility Model (FART + FORMULA)

The evaluation pipeline is divided into two stages:

### 1️⃣ Hard Constraints — **FART**
If any fail, provider is automatically **Not Eligible**.

- **F**atigue: max hours, min rest, rolling limits  
- **A**vailability: time-off, conflicts, overlapping assignments  
- **R**estrictions: facility bans, role restrictions, credential exclusions  
- **T**ravel: adjacency, travel time, schedule feasibility  

### 2️⃣ Soft Constraints — **FORMULA**
Used to *rank* eligible providers.

- **F**airness (distribution, seniority, continuity)  
- **O**perational preferences (provider, facility, shift matching)  
- **R**ate optimization / billing alignment  
- **M**atching patterns (historical patterns, continuity of care)  
- **U**nique templates (rotational templates, staff templates)  
- **L**oad balancing (preventing overwork)  
- **A**djacency soft rules (minor penalties for gaps or travel effort)  

The final score determines **who is recommended**.

Not the full list but definitely memorable.

---

## 📡 API Endpoints

### `POST /evaluate`
Evaluates a single provider against a single shift.

### Future Endpoints
- `POST /evaluate/batch` — multi-provider scoring  
- `POST /evaluate/matrix` — provider × shift matrix evaluation  
- `GET /health` — health check  
- `GET /version` — service metadata
- `POST /auto-assign` — call assign APP

---

## 🗂 Project Goals

- Provide a **deterministic**, **auditable**, and **explainable** eligibility result
- Scale instantly under load using lightweight AOT containers
- Support rule expansion without rewriting core logic
- Integrate seamlessly with the Bolt Assignment Engine (OR-Tools)
- Enable AI-driven scheduling decisions

---

## 📦 Deployment

The Eligibility Engine is deployed as a container:

- Azure Container Apps  
- Azure Kubernetes Service  
- Local Docker environment  

The service is stateless and horizontally scalable.

---

## 🧪 Testing

The project will include tests for:

- Hard rule evaluation  
- Soft scoring accuracy  
- Travel adjacency logic  
- Template matching  
- Batch provider scoring  
- Integration with Bolt shared libraries  

---

## 📜 License

This repository is part of the **Bolt Platform** and is **private**.  
Commercial use or redistribution is restricted.

---

## 🙌 Contributing

Internal team members may create feature branches and submit PRs.

Naming convention:

---

## 🧱 Future Enhancements

- ML-driven preference prediction  
- Dynamic weighting of soft constraints  
- Provider embeddings for pattern matching  
- Explainability API (why a provider did/did not qualify)  
- Real-time optimization during shift creation  
- Integration with the AI App Builder for auto-generated rule definitions  

---

# 💡 Summary

The Bolt Eligibility Engine is the **brains** behind staffing safety, compliance, and fit.  
It ensures only the right providers can work the right shifts — instantly, reliably, and explainably.


