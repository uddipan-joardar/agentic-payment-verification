# 🤖 Agentic Payment Verification System

> **Multi-agent LangGraph system for enterprise payment package verification**  
> LangGraph · FastAPI · Azure Blob Storage · Azure Key Vault · React · Azure Web App

---

## 🎯 Business Problem

Enterprise finance and operations teams manually verified payment packages — checking completeness, consistency, and compliance rule adherence file by file. High volume, repetitive, and error-prone.

## ✅ Solution

A **multi-agent LangGraph system** where specialized AI agents handle each verification step autonomously — with structured validation, automatic retries on inconsistencies, and correction prompts before final approval routing.

## 📊 Impact

| Metric | Result |
|---|---|
| Manual package checks | Eliminated |
| Business self-service | Full — ops teams verify independently |
| Turnaround time | Significantly reduced |
| Error rate | Reduced via structured agent validation |

---

## 🏗️ Multi-Agent Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    REACT FRONTEND UI                        │
│         Upload · Track Status · Review Results             │
└──────────────────────┬─────────────────────────────────────┘
                       │ HTTP via FastAPI
                       ▼
┌────────────────────────────────────────────────────────────┐
│                   FASTAPI BACKEND                           │
│     Routes requests · Manages agent sessions               │
└──────────────────────┬─────────────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────────────┐
│              LANGGRAPH ORCHESTRATOR                         │
│                                                            │
│  ┌──────────────┐   ┌──────────────┐   ┌───────────────┐  │
│  │  INGESTION   │──▶│  VALIDATION  │──▶│  CORRECTION   │  │
│  │    AGENT     │   │    AGENT     │   │    AGENT      │  │
│  │              │   │              │   │               │  │
│  │ Reads from   │   │ Checks each  │   │ Prompts LLM   │  │
│  │ Azure Blob   │   │ field against│   │ to fix issues │  │
│  │ Storage      │   │ rules        │   │ + retries     │  │
│  └──────────────┘   └──────────────┘   └───────────────┘  │
│                                               │            │
│                                               ▼            │
│                              ┌────────────────────────┐    │
│                              │    ROUTING AGENT       │    │
│                              │ Approve / Flag / Reject│    │
│                              └────────────────────────┘    │
└────────────────────────────────────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────────────┐
│                   AZURE INFRASTRUCTURE                      │
│  Azure Blob Storage (files) · Azure Key Vault (secrets)    │
│  Azure Web App (deployment) · Azure DevOps (CI/CD)         │
└────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Agent Framework | LangGraph |
| LLM | Azure OpenAI GPT-4o |
| API Layer | FastAPI |
| Frontend | React |
| File Storage | Azure Blob Storage |
| Secret Management | Azure Key Vault |
| Deployment | Azure Web App |
| CI/CD | Azure DevOps |
| Language | Python 3.10+ |

---

## 📁 Repository Structure

```
agentic-payment-verification/
├── agents/
│   ├── orchestrator.py            # LangGraph state machine + agent routing
│   ├── ingestion_agent.py         # Azure Blob file reading + parsing
│   ├── validation_agent.py        # Rule-based + LLM field verification
│   ├── correction_agent.py        # LLM correction prompts + retry logic
│   └── routing_agent.py           # Final approve/flag/reject decision
├── api/
│   └── main.py                    # FastAPI endpoints
├── frontend/
│   └── src/
│       ├── App.jsx                # React UI
│       └── components/
│           ├── UploadPanel.jsx
│           └── ResultsPanel.jsx
├── config/
│   └── keyvault_config.py         # Azure Key Vault integration
├── tests/
│   └── test_agents.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## 🔑 Key Engineering Decisions

**Why LangGraph over a simple LangChain chain?**
Payment verification is stateful — each agent step depends on the previous result, with conditional branching (retry if invalid, escalate if unfixable). LangGraph's state machine model handles this cleanly; a linear chain cannot.

**Why automatic retry with correction prompts?**
Rather than failing immediately on inconsistent data, the correction agent prompts the LLM to reason about what the correct value should be based on document context. This mimics how a human reviewer would handle ambiguous data — attempt to resolve before escalating.

**Why FastAPI + React over Streamlit?**
Streamlit is fast to prototype but not suitable for a production system that ops teams use daily. FastAPI + React gives a proper API boundary, allows future integrations (webhook triggers, ERP system calls), and provides a professional UI that non-technical users trust.

---

## 📬 Contact

**Uddipan Joardar** — [LinkedIn](https://linkedin.com/in/uddipan-joardar38302580) · [Email](mailto:dip.joardar@gmail.com)
