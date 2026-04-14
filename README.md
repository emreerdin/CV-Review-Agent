# CV-Review-Multi-Agent-System

> Multi-agent CV review system — Recruiter, Tech, and Coach agents evaluate in parallel, Orchestrator delivers the final verdict.

---

## Problem

Single-model CV review gives one perspective. A recruiter cares about keywords and formatting. A tech lead cares about project depth and stack relevance. A career coach cares about narrative and impact. One prompt can't do all three well.

CV Review uses a multi-agent architecture where each agent has a defined role, evaluates independently, and an orchestrator synthesizes the final decision.

---

## Architecture

```
CV Input (PDF / Text)
    ↓
Pipeline Coordinator
    ├── Recruiter Agent  — keywords, format, readability
    ├── Tech Agent       — technical skills, projects, stack depth
    └── Coach Agent      — narrative, career alignment, impact
    ↓
Orchestrator Agent — synthesizes all feedback → final verdict
    ↓
Review stored to user history (per-agent response + final decision)
```

---

## Agent Roles

| Agent | Evaluates |
|---|---|
| Recruiter Agent | ATS compatibility, keyword coverage, formatting, first impression |
| Tech Agent | Technical depth, project quality, stack relevance, credibility |
| Coach Agent | Career narrative, achievement framing, improvement areas |
| Orchestrator Agent | Synthesizes all three → final structured verdict |

---

## Module Overview

| Module | Responsibility |
|---|---|
| `agents/` | Recruiter, Tech, Coach, Orchestrator agent definitions |
| `pipeline/` | CV processing flow and inter-agent data routing |
| `db/` | User, purchase, and review history persistence (SQLite) |
| `schemas/` | Data models and validation |
| `utils/` | Shared helper functions |
| `main.py` | Application entry point |

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-WSGI-lightgrey)
![Gemini](https://img.shields.io/badge/Gemini-2.0_flash-orange)
![SQLite](https://img.shields.io/badge/SQLite-DB-blue)
![Jinja2](https://img.shields.io/badge/Jinja2-Templates-green)

---

## Product Features

- User authentication (register / login)
- One free trial review per account
- Credit packages: 5 / 10 / 15 CV reviews
- Full review history — per-agent response + final verdict stored per user

---

## Status

This repository is a system overview. Source code is available upon request.  
For inquiries → [emreerdin.com/contact](https://www.emreerdin.com/contact)
