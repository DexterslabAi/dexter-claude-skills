---
name: ai-build-checklist
description: A delivery checklist for building AI agents, LLM tools and data dashboards, from scoping to handover. Use when planning, building, reviewing or demoing an AI agent, automation or dashboard.
license: MIT
---

# AI Build Checklist

A practical checklist for shipping AI agents, LLM-powered tools and dashboards that hold up in front of stakeholders. Work through each stage in order and do not skip the verify step.

## 1. Scope

- [ ] **One-line outcome:** who uses it, to do what, and how success is measured.
- [ ] **Baseline:** how the task is done today, and how long it takes.
- [ ] **Out of scope:** written down, so features do not creep in.
- [ ] **Data:** where it comes from, who owns it, and whether it is sensitive or personal.

**Verify:** a stakeholder can repeat the outcome back in one sentence.

## 2. Design

- [ ] Simplest approach first: a single prompt or a script before a multi-agent system.
- [ ] Inputs, outputs and the human approval points are drawn as a simple flow.
- [ ] Tools and permissions are the minimum the task needs.
- [ ] Model choice is justified by cost, speed and quality, not novelty.

**Verify:** each component traces to the outcome. Remove anything that does not.

## 3. Build

- [ ] Prompts and config live in version control, not in someone's chat history.
- [ ] Secrets stay in environment variables, never in code or prompts.
- [ ] Failures are visible: log inputs, outputs, tool calls and errors.
- [ ] Outputs that matter are structured (JSON or a schema), not free text.

**Verify:** a new person can run it from the README.

## 4. Evaluate

- [ ] A small test set of real cases (10 to 50), including awkward edge cases.
- [ ] Clear pass criteria for each case, checked automatically where possible.
- [ ] Hallucination check: claims trace back to source data.
- [ ] Cost and latency per run are measured.

**Verify:** results are recorded, not remembered.

## 5. Dashboards specifically

- [ ] Every chart answers a named question. If it does not, cut it.
- [ ] Key numbers first (KPI tiles), detail below.
- [ ] Consistent colours: one colour means one thing everywhere.
- [ ] Definitions and data freshness are visible on the page.
- [ ] Works on a laptop screen and on mobile.

## 6. Govern

- [ ] Personal data is minimised and handled in line with GDPR.
- [ ] A human approves any action that is irreversible or external.
- [ ] Known limitations are written down in plain language.

## 7. Demo and hand over

- [ ] Demo uses a real scenario and shows the before and after.
- [ ] Lead with the business result, then the architecture.
- [ ] README covers purpose, setup, usage, limitations and owner.

**Verify:** the outcome metric from stage 1 is reported with evidence.
