# Agentic Financial Advisor Chatbot

A conversational financial advisor agent built with LangGraph and LangChain's `create_agent` API. The agent manages multi-turn conversations about personal finances — checking balances, reviewing transactions, calculating budgets, and executing transfers — while dynamically adapting its behavior based on the user's membership tier.

## Features

- **Tier-based model routing** — basic users get `gpt-4o-mini` (512 tokens), premium users get `gpt-4o` (2048 tokens), and platinum users get an uncapped `gpt-4o` instance, selected at runtime via middleware
- **Dynamic system prompts** — the agent's persona and verbosity adapt to the membership tier
- **Financial tools** — account balance lookup, transaction history, budget allocation calculator, and inter-account money transfers with validation
- **Structured output** — responses return a `FinancialResponse` Pydantic model with `summary`, `details`, `action_items`, `warnings`, and `confidence`
- **Multi-turn memory** — conversation history is persisted with LangGraph's `InMemorySaver` checkpointer, scoped by `thread_id`
- **Streaming** — supports token-level streaming via `agent.stream()` in both `updates` and `values` modes
- **Middleware error handling** — a `@wrap_tool_call` middleware catches `ValueError` and `KeyError` from tools and returns graceful messages instead of crashing

## Architecture

```
User Query
    │
    ▼
Middleware Pipeline
    ├── dynamic_model_selector  →  routes to basic / premium / platinum model
    ├── tier_based_prompt       →  injects tier-specific system prompt
    └── handle_tool_errors      →  wraps tool calls with graceful error recovery
    │
    ▼
ReAct Agent Loop (LangGraph)
    ├── get_account_balance
    ├── get_recent_transactions
    ├── calculate_budget
    ├── get_personalized_greeting
    └── transfer_money
    │
    ▼
FinancialResponse (structured Pydantic output)
```

User context (`user_id`, `user_name`, `membership_tier`, `preferred_currency`) is injected at runtime via a typed `UserContext` dataclass and made available to all tools through LangChain's `ToolRuntime`.

## Setup

1. **Clone the repo and install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

2. **Set your OpenAI API key**

   Create a `.env` file in the project root:

   ```
   OPENAI_API_KEY=sk-...
   ```

3. **Run the agent**

   ```bash
   python finance-agent.py
   ```

   Uncomment the test blocks inside `main()` to exercise individual features (balance check, transfers, structured output, memory, streaming).

## Usage Examples

```python
from finance_agent import agent, UserContext

alice = UserContext(
    user_id="user_001",
    user_name="Alice Johnson",
    membership_tier="platinum",
    preferred_currency="USD"
)

response = agent.invoke(
    {"messages": [{"role": "user", "content": "What's my financial situation?"}]},
    context=alice,
    config={"configurable": {"thread_id": "alice-001"}}
)

structured = response["structured_response"]
print(structured.summary)
print(structured.action_items)
```

## Membership Tiers

| Tier     | Model       | Token Limit | Prompt Style              |
|----------|-------------|-------------|---------------------------|
| basic    | gpt-4o-mini | 512         | Concise and direct        |
| premium  | gpt-4o      | 2048        | Friendly and informative  |
| platinum | gpt-4o      | Unlimited   | Thorough and consultative |

## Tech Stack

- [LangGraph](https://github.com/langchain-ai/langgraph) — stateful agent graph execution
- [LangChain](https://github.com/langchain-ai/langchain) — tool definitions, middleware, model abstraction
- [OpenAI](https://platform.openai.com/) — GPT-4o / GPT-4o-mini language models
- [Pydantic](https://docs.pydantic.dev/) — structured response schema
