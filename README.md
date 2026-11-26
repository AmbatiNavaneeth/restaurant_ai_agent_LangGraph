# Restaurant Order Management AI Agent (LangGraph)

A stateful, fault-tolerant restaurant order management AI agent built with **LangGraph** and **Groq (`openai/gpt-oss-120b`)**. 

The system uses a **centralized "Brain" (`llm`) architecture**: every execution node updates the shared `State` with a status and retry count, and reports back to the `llm` node to decide what to communicate to the customer and which node executes next.

---

## Architecture & Agent Flow

```text
                        ┌───────────────────────────────────┐
                        │                                   │
                        ▼                                   │
[START] ──► [user_input] ──► [llm] ◄────────────────────────┤
                             │ │ │                          │
        ┌────────────────────┘ │ └────────────────────┐     │
        │ (placed)             │ (cook)               │ (serve)
        ▼                      ▼                      ▼     │
 [order_confirm]             [cook]                [serve]  │
        │                      │                      │     │
        └──────────────────────┴──────────────────────┴─────┘
                     (all nodes report back to llm)
                               │
                               ├── (awaiting_user) ──► [user_input]
                               └── (done / failed) ──► [END]
```

### How the Flow Works
1. **Input & Intent Extraction (`user_input` → `llm`):**
   * Reads user input (supports CLI `input()` or injected `input_fn` via `RunnableConfig` for automated testing).
   * Uses structured output (`OrderIntent`) to classify messages into `new_order`, `accept_partial`, or `unrelated`.
   * Rejects off-topic messages and decrements `order_retries`.
2. **Inventory & Fuzzy Matching (`order_confirm` → `llm`):**
   * Uses `difflib` fuzzy matching (`find_menu_item`) to handle minor typos or variations (e.g., `"piza"` → `"pizza"`, `"biryani rice"` → `"biryani"`).
   * Evaluates stock against `MENU` and writes `confirmed`, `partial`, or `unavailable` to `status`.
   * If `partial` or `unavailable`, the `llm` prompts the user to accept the partial stock or place a new order (up to `3` order attempts).
3. **Kitchen Execution (`cook` → `llm`):**
   * Simulates cooking with a `60%` success probability (`COOK_SUCCESS_PROB`).
   * Reports `ready` or `cook_failed` back to `llm`. If failed, the `llm` re-triggers `cook` until `cook_retries` (`2`) is exhausted.
4. **Serving Execution (`serve` → `llm`):**
   * Simulates serving with a `60%` success probability (`SERVE_SUCCESS_PROB`).
   * Reports `complete` or `serve_failed` back to `llm`. If serving fails, the `llm` routes back to `cook` to remake the dish—provided both `serve_retries` (`2`) and `cook_retries` (`2`) remain available.
5. **Completion (`llm` → `END`):**
   * Sets `final_result` (`done` or `failed`), generates a natural-language confirmation or apology, and terminates the graph.

---

## State Schema (`State`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `messages` | `Annotated[list, add_messages]` | Full conversation history between user and assistant |
| `order` | `OrderDetails` | Nested dict with `dish_name`, `required_quantity`, and `available_quantity` |
| `status` | `Status` (`Literal`) | Two-sided state flag written by nodes (`confirmed`, `ready`, etc.) and read/updated by `llm` (`placed`, `cook`, `serve`, `done`, `failed`) |
| `order_retries` | `int` | Remaining valid order attempts (default: `3`) |
| `cook_retries` | `int` | Remaining kitchen re-cook attempts (default: `2`) |
| `serve_retries` | `int` | Remaining serving re-attempts (default: `2`) |
| `final_result` | `str` | Final outcome of the session |

---

## Prerequisites & Setup

1. **Install dependencies with `uv`:**
   ```bash
   uv add langgraph langchain-groq python-dotenv pydantic
   ```

2. **Configure your Groq API key:**
   Create a `.env` file in the project root:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

---

## How to Run

Run the interactive CLI agent:

```bash
uv run src/restaurant_ai_agent/main.py
```
*(Adjust the path if your script is located in the root directory, e.g., `uv run main.py`.)*

### Running Automated Test Scenarios
Because `user_input` accepts an optional `input_fn` inside `RunnableConfig`, you can simulate multi-turn test cases without manual typing:

```python
inputs = iter(["What is 2+2?", "I want 5 dosas", "no", "10 pastas"])
config = {"configurable": {"input_fn": lambda prompt: next(inputs)}}
result = app.invoke(initial_state(), config=config)
```
