## How the Agent Works

```text
Question
   ↓
Groq LLM
   ↓
Selects Tools
   ↓
Yahoo Finance
   ↓
Fetches Stock Data
   ↓
Groq Compares Results
   ↓
Structured JSON Answer
```

## What I Learned

- Pydantic helps organise the final answer in a fixed format.
- The `@tool` decorator makes Python functions available for the LLM to use.
- Yahoo Finance fetches stock data, while Groq understands the question, selects the required tools and compares the results.
- I understood how different components work together to make an AI agent.

## Agent's Response

**Question:** Is TCS more profitable than Infosys right now?

```json
{
  "verdict": "Yes, TCS is more profitable than Infosys.",
  "numbers_used": {
    "Infosys_profit_margin_pct": 16.22,
    "TCS_profit_margin_pct": 18.22
  },
  "reasoning": "TCS has a higher profit margin than Infosys."
}
```

## Overall Understanding

The main goal of this project is agent orchestration, where different specialised agents work together to handle tasks and generate a useful final answer. This gave me a basic understanding of how LLMs, tools and data work together to build AI agents.
