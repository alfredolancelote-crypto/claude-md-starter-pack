# CLAUDE.md — AI Agent / LLM App (Python)

## Project Overview
AI agent or LLM-powered application using Python, with tool use, memory, and production-ready patterns.

## Tech Stack
- **LLM SDK:** Anthropic Python SDK (or OpenAI)
- **Agent Framework:** LangGraph or custom
- **Vector DB:** Pinecone or pgvector (Supabase)
- **Memory:** Redis (short-term) + pgvector (long-term)
- **API Layer:** FastAPI
- **Language:** Python 3.12+

## Project Structure
```
app/
├── agents/
│   ├── base.py             # Base agent class
│   └── [agent_name].py     # Specific agent implementations
├── tools/                  # Agent-callable tools
│   ├── base.py             # Tool base class
│   └── [tool_name].py
├── memory/
│   ├── short_term.py       # Redis conversation memory
│   └── long_term.py        # Vector search memory
├── llm/
│   ├── client.py           # LLM client wrapper
│   └── prompts.py          # Prompt templates
├── api/                    # FastAPI routes
└── config.py
```

## Code Conventions

### LLM Client
- Wrap the SDK in a client class — don't call `anthropic.messages.create()` directly in business logic
- Always set `max_tokens` explicitly — never rely on default
- Log token usage for cost tracking
- Retry with exponential backoff on rate limits

```python
class LLMClient:
    def __init__(self, model: str = "claude-opus-4-6"):
        self.client = Anthropic()
        self.model = model
    
    async def complete(self, messages: list[dict], system: str, max_tokens: int = 2048) -> str:
        response = await self.client.messages.create(
            model=self.model,
            max_tokens=max_tokens,
            system=system,
            messages=messages,
        )
        return response.content[0].text
```

### Tool Use Pattern
- Each tool is a class with `name`, `description`, `input_schema`, and `execute()` method
- Input schema matches Anthropic's tool schema format exactly
- Tools should be pure functions of their inputs — no hidden state
- Always validate tool inputs before executing
- Return structured data, not strings where possible

```python
class SearchTool:
    name = "search_web"
    description = "Search the web for current information"
    input_schema = {
        "type": "object",
        "properties": {"query": {"type": "string", "description": "Search query"}},
        "required": ["query"],
    }
    
    async def execute(self, query: str) -> dict:
        results = await search_api(query)
        return {"results": results[:5], "query": query}
```

### Prompt Engineering
- System prompts in `llm/prompts.py` — never inline in agent code
- Use XML tags to separate sections in prompts: `<instructions>`, `<context>`, `<examples>`
- Pin the prompt version alongside the model version (both affect behavior)
- Keep prompts in version control — treat as code

### Memory
- Conversation history: last N messages in Redis (fast, ephemeral)
- Long-term memory: embeddings in pgvector (semantic search)
- Always truncate context to fit within model's context window
- Summarize old conversation segments rather than dropping them

### Agent Loop
```python
while True:
    response = await llm.complete(messages, system=system_prompt)
    
    if response.stop_reason == "end_turn":
        return response.content
    
    if response.stop_reason == "tool_use":
        tool_results = await execute_tools(response.tool_calls)
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})
```

## Environment Variables
```
ANTHROPIC_API_KEY=
OPENAI_API_KEY=             # Optional fallback
PINECONE_API_KEY=
PINECONE_INDEX=
REDIS_URL=
DATABASE_URL=
MAX_AGENT_ITERATIONS=10     # Safety limit
```

## Safety & Reliability
- Set max iterations on all agent loops — prevent infinite loops
- Timeout on individual tool executions (30s default)
- Human-in-the-loop checkpoints for destructive actions (delete, send email, make payment)
- Log every LLM call with input/output for debugging
- Rate limit per user — LLM costs money

## Testing
- Unit test tools independently — mock external APIs
- Test agent with fixed seed / deterministic responses for regression tests
- Evaluation dataset: 10-20 input/expected output pairs per agent
- Cost testing: track token usage per test run; alert if cost spikes

## Common Pitfalls
- Never trust LLM output as safe input to SQL/shell — always sanitize
- `tool_use` stop reason can include both text and tool calls — handle both
- Context window: 200K tokens sounds like a lot, but large tool results fill it fast
- Streaming responses: parse incrementally — don't buffer the entire response
- Temperature 0 for deterministic tasks (extraction, classification), >0 for creative tasks
