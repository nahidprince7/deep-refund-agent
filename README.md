# Refund Desk

An AI agent that works a queue of e-commerce return requests on its own, built with **Python** and **LangChain Deep Agents**.

NestCart is a fictional online shop. For each return request, the agent reads the order, the product, the customer and the return policy, then gives one of three answers:

- **Approve**: give the money back (it works out the refund in taka)
- **Reject**: say no
- **Escalate**: pass it to a human colleague

At the end, the agent's answers are scored against an answer key it never sees. It runs on a free AI model, so a run costs nothing.

## How it works

![The manager agent hands each request to a fresh subagent; a hidden answer key scores the decisions](docs/images/how-it-works.png)

1. A **manager agent** makes a to-do list with one item per request.
2. It hands each request to a **`refund-claims-handler` subagent**. Each one starts with a clean context, so details from one customer never leak into the next.
3. The handler reads the request, order, product, customer and policy from the `desk/` folder, then writes its decision to `desk/decisions/<request id>.json`.
4. When the queue is done, the manager writes `desk/handover.md`, a short note for the support team.
5. The notebook compares every decision with the answer key in `data/evals/`.

The policy is in [`data/return_policy.md`](data/return_policy.md). Its checks must be applied in this order, and the first check that gives an answer decides the request:

![Six checks, in a fixed order, decide every request](docs/images/decision-flowchart.png)

## Results

A full run of all 8 requests with `nvidia/nemotron-3-ultra-550b-a55b:free`:

![7 of 8 right: every request the agent finished was right; R-108 was cut off by the free daily limit](docs/images/results.png)

Every request the agent finished was right. The last one was never decided because the free account ran out of requests (see [Free account limits](#free-account-limits)).

## Run it yourself

### What you need

- **uv**, the Python package manager: [install it](https://docs.astral.sh/uv/getting-started/installation/). uv also installs Python 3.12 for you if you don't have it.
- **A free OpenRouter account** for the AI model: sign up at [openrouter.ai](https://openrouter.ai).
- **A way to open a Jupyter notebook**: VS Code with the Python and Jupyter extensions, or Jupyter Lab (step 4 shows both).

### Steps

1. Get the code. On this repo's GitHub page, click the green **Code** button and copy the URL, then:

   ```bash
   git clone <the URL you copied>
   cd deep-refund-agent
   ```

2. Install the packages:

   ```bash
   uv sync
   ```

3. Add your OpenRouter key. Create a key at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys), then:

   ```bash
   cp .env.example .env
   ```

   Open `.env` and replace `your-openrouter-key` with your key.

4. Open the notebook, using **one** of these:

   - **VS Code**: open the `deep-refund-agent` folder, open `refund_desk.ipynb`, click **Select Kernel** at the top right and pick the `.venv` environment.
   - **Jupyter Lab**: run `uv run --with jupyterlab jupyter lab refund_desk.ipynb`. It opens in your browser and uses the project's packages.

5. Run all the cells from top to bottom. In VS Code that's **Run All** at the top; in Jupyter Lab it's **Run > Run All Cells**.

### What you'll see

- **Part 3** prints every step as the agent works. The subagent's steps are indented.
- **Part 4** prints the score, such as `3 of 3 right`, and a table of each decision next to the right one.
- The last cell shows the handover note the agent wrote.
- The decision files are in `desk/decisions/`. Each has a `rationale` that explains the agent's reasoning.

By default `TINY = True`, so the notebook runs just 3 requests: one approve, one reject and one escalate. To run all 8, set `TINY = False` in Part 1. Read the next section first.

## Free account limits

A free OpenRouter account allows **50 requests a day** to free models. Each return request takes the agent roughly 8 model calls, plus a few for the manager.

- The 3-request `TINY` run fits easily.
- A full 8-request run needs more than 50 calls, so the last request may not get decided. That is what happened in the results above.

To run the full queue without being cut off, add 10 credits to your OpenRouter account. That raises the limit to 1,000 free requests a day.

## Change the model

Free models on OpenRouter come and go. If the run fails with a `404 ... is no longer available` error, pick another model:

1. Go to [openrouter.ai/models](https://openrouter.ai/models), search for `free`, and under **Supported Parameters** pick **tools**. The agent needs a model that supports tool calling.
2. Copy the model's id, such as `nvidia/nemotron-3-ultra-550b-a55b:free`.
3. In Part 2 of the notebook, change the `model=` line in `ChatOpenAI(...)` and run the notebook again.

## Troubleshooting

| What you see | What to do |
|---|---|
| `No OpenRouter API key found` | Check that `.env` exists in the project folder and has your key in it. Then restart the kernel. |
| `401 ... Missing Authentication header` | The key in `.env` is wrong. Copy it again from [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) and restart the kernel. |
| `404 ... is no longer available on OpenRouter` | The free model was removed. [Change the model](#change-the-model). |
| `429 Rate limit exceeded: free-models-per-day` | You used today's 50 free requests. Wait until tomorrow, or see [Free account limits](#free-account-limits). |
| Steps stall, then retry | Free models are often busy. The notebook waits and tries again by itself. |
| `0 of 3 right` with every decision `missing` | The run stopped before the agent wrote any decisions. Scroll up to Part 3 for the error. |

## Files

| Path | What it is |
|---|---|
| `refund_desk.ipynb` | The notebook: build the desk, set up the agent, run it, score it |
| `data/return_policy.md` | The rules the agent follows |
| `data/refund-claims.json` | Eight return requests |
| `data/orders.json`, `products.json`, `customers.json` | The records the agent looks up |
| `data/evals/decisions.json` | The answer key, used only for scoring |
| `docs/images/` | The pictures in this README |
| `desk/` | Created when you run the notebook: the agent's working folder, with its decisions and handover note (not in git) |
