---
title: "AI Agents & Workflows"
track: "ai"
tagline: "An agent that tests web apps, and workflows that survive a crash."
brief: >-
  Current work on the Tamayuz AI engineering track. An agent runs browser test
  cases against a web app and reports what passed and failed, alongside durable
  workflows built to carry on after something breaks.
role: "Team leader, AI engineering track"
period: "Oct 2026 – Present"
stack:
  - "LangGraph"
  - "Playwright MCP"
  - "Temporal"
  - "FastAPI"
  - "Pydantic"
  - "Docker Compose"
highlights:
  - "Built an AI testing agent with LangGraph and Playwright MCP that runs browser test cases against a web app and reports pass or fail."
  - "Built durable workflows with Temporal and Docker Compose, using retry policies and timeouts, with tests that prove they recover from a crash."
  - "Developed FastAPI services with Pydantic validating the data."
repo: null
repoNote: "In progress on the Tamayuz Program"
order: 1
featured: true
---

This is what I am working on now, as a team leader on the AI engineering track of
the Tamayuz Program. It has two halves: agents that do a job, and workflows that
make sure a job gets finished.

## The testing agent

The agent is built with **LangGraph** and drives a real browser through
**Playwright MCP**. It is given test cases for a web app, runs them in the
browser, and reports whether each one passed or failed.

## Workflows that recover

The second half is about what happens when something goes wrong halfway through.
The workflows run on **Temporal** with Docker Compose. Retry policies and
timeouts cover the ordinary failures, and crash-recovery tests cover the other
kind.

Around both sit **FastAPI** services, with Pydantic validating the data.
