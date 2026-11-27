# Project Sentinel — Autonomous Financial Hedging Agent Architecture

Architecture proposal for an autonomous AI agent that monitors real-time currency fluctuations and **safely queues** hedging trades to reduce risk for a banking client.

> Architecture/design project. Client names are part of the project scenario.

## Architecture
- **Controller:** always-on orchestrator. Polls the FX market stream, compares signals (spot rate, 24h change, implied volatility) against each portfolio's thresholds, and triggers planning when a threshold is breached.
- **Planner:** uses an LLM (OpenAI API) to break an event into an ordered, verifiable plan: confirm the move, quantify exposure, decide whether to hedge, size the hedge.
- **Executor:** calls tools through LangChain wrappers, built strictly from each tool's input schema. It never executes trades; it only stages them in a pending-approval queue.

## Safety by design
- **Self-reflection** after every step: outputs are checked against tool data and valid ranges, so hallucinated figures are rejected before they reach a recommendation.
- **Human-in-the-Loop** checkpoints before any trade.
- **Per-tool fallbacks**, so one failing API doesn't crash the whole system.
- **Modular vs. static:** the proposal explains why a modular agent beats a hard-coded script in a changing FX market.

## Tech stack
LangChain · OpenAI API · Agentic AI design (tool-chaining, self-reflection, HITL)

## Repository structure
```
submissions/architecture_proposal_reply.md   # Full architecture proposal
architecture_proposal_template.md             # Proposal template
tool_catalog.json                             # Enterprise tool definitions used by the agent
```
