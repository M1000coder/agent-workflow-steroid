# Agent Workflow Steroid

![Agent Workflow Steroid](assets/hero.svg)

**Know which step blocks your agent workflow — and what it costs when it retries.**

> Proof: DAG validation, critical path, parallel levels and seeded Monte-Carlo cost/success simulation (p50–p99).
> **Try it: open `index.html`, load the sample workflow, find the bottleneck.**

## Problem

Agent workflows are usually sketched on a whiteboard and built blind. Nobody knows which steps can run in parallel, which step actually decides the finish time, what a run costs, or how often retries and failures will blow the timeout — until production tells them.

## Result

A local-first DAG planner and simulator: model each step (agent, tool, human, decision) with duration, cost, tokens, retries and failure rate; get cycle/dependency validation, parallel levels, critical path, slack, cost and success probability instantly, then Monte-Carlo simulate thousands of runs for realistic p50/p95 finish times.

## Try it (30 seconds)

1. Open `index.html` — the Research agent sample is already loaded.
2. Read the critical path and makespan in section 3.
3. Click **Run simulation** and compare p50 vs p95.
4. Edit any duration or dependency and watch the schedule update live.

No install, no account, no build step: open `index.html` in any modern browser. It works offline, stores data only in your browser's localStorage, and makes zero network calls.

## Features

- Step editor with types, duration, cost, tokens, retries, failure rate, dependencies
- DAG validation: cycles, duplicate ids, unknown/self dependencies, disconnected steps
- Topological parallel levels + visual diagram (critical path highlighted)
- Critical path, slack per step, bottleneck, parallelism gain
- Seeded Monte-Carlo simulation (reproducible) with success rate and p50/p90/p95/p99
- Two built-in samples, JSON import/export, copyable summary, localStorage persistence
- Mobile-friendly, keyboard accessible, works offline, zero network calls

## Import / export

Use the Export button to download your work as JSON and Import to restore it on any machine. Nothing is uploaded anywhere.

## Tests

```bash
node tests/test.js
```

The tests extract the real engine embedded in `index.html` and verify it directly — no duplicated logic.

## Honest limits

This is a planning simulator, not an agent runtime. Durations, costs and failure rates are your estimates; the simulation assumes unlimited parallelism and independent failures with 0.7×–1.5× duration jitter. It does not run agents or call any model API.
