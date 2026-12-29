---
title: "AI Clinic Front-Desk Assistant"
track: "ai"
tagline: "An AI front desk for a clinic that knows when to ask a human."
brief: >-
  An AI assistant for a clinic's front desk. It answers patient questions from
  the clinic's own documents, books appointments, and holds risky actions until
  a member of staff approves them.
role: "Team lead of four, Product Owner and Scrum Master"
period: "Oct 2026 – Nov 2026"
stack:
  - "LangGraph"
  - "MCP"
  - "Qdrant"
  - "FastAPI"
  - "PostgreSQL"
  - "Docker Compose"
highlights:
  - "Built the LangGraph agent core: intent classification, confidence-based routing, and a rule-based safety gate for emergencies."
  - "Refactored it into an agent calling four MCP servers, secured with Google OAuth and per-user JWT scoping."
  - "Answers patient questions from clinic documents using RAG, with Qdrant for vector search."
  - "Led a four-person Scrum team as Product Owner and Scrum Master."
  - "Delivered with 80% test coverage enforced in CI, and deployed to an Ubuntu server."
repo: "https://github.com/6qzr/Owlgent-Workspace"
repoLabel: "View on GitHub"
repoNote: null
order: 1
featured: true
---

This is an AI assistant for a clinic's front desk. Patients ask it questions and
it answers from the clinic's own documents. It books appointments. When an
action is risky, it does not go ahead on its own: it holds the action until a
member of staff approves it.

I led the team of four that built it on the Tamayuz Program, as both Product
Owner and Scrum Master, and built the agent core.

## The agent core

The core is written in **LangGraph**. It classifies what the patient wants, then
routes the request according to how confident it is in that reading. Emergencies
go through a safety gate made of plain rules rather than a model's judgement.

## Four servers, scoped per user

The first version was then refactored into an agent that calls four **MCP**
servers. They are secured with Google OAuth, and every call is scoped to the
individual user with a JWT. Document search runs on **Qdrant**.

## Delivery

The system runs on FastAPI and PostgreSQL with Docker Compose, deployed to an
Ubuntu server. CI enforces 80% test coverage.
