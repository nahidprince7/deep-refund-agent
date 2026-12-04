# Refund Desk

An AI agent that works a queue of e-commerce return requests on its own, built with **LangChain Deep Agents**.

NestCart is a fictional online shop. For each return request, the agent reads the order, the product, the customer and the return policy, then decides to **approve** (with a refund in taka), **reject** or **escalate** to a colleague. A manager agent keeps a to-do list and hands each request to a `refund-claims-handler` subagent, which starts with a clean context for every request. At the end, the agent's decisions are scored against an answer key it never sees.

## How it works

```
data/  ──► desk/ (refund-claims, orders, products, customers, return_policy.md)
                │
                ▼
      Manager agent ── write_todos (to-do list)
                │
                └── task ──► refund-claims-handler subagent (one per request)
                                 read_file ... ──► decisions/<id>.json
                │
                ▼
      handover.md  +  score against data/evals/decisions.json
```

## Run it

1. Install the packages: `uv sync`
2. Copy `.env.example` to `.env` and add your OpenRouter key (a free account works)
3. Open `refund_desk.ipynb`, pick the `.venv` kernel and run the cells

It uses a free model on OpenRouter, so a run costs nothing.

## Files

| Path | What it is |
|---|---|
| `refund_desk.ipynb` | The notebook: build the desk, set up the agent, run it, score it |
| `data/return_policy.md` | The rules the agent follows |
| `data/refund-claims.json` | Eight return requests |
| `data/orders.json`, `products.json`, `customers.json` | The records the agent looks up |
| `data/evals/decisions.json` | The answer key, used only for scoring |
