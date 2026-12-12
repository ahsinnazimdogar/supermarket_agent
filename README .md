# Campus Mart Assistant (HCCDA-AI Final Lab 2)

**Name:** Ahsan  
**Roll number:**  
**Class:** 

A small customer assistant for a supermarket, built with RAG and MCP.

- `search_policy`: RAG tool that reads `data/store_policy.txt`
- `check_stock`: MCP tool served by `stock_server.py`
- The agent uses one tool, both tools, or says it does not know.

## How to run

Install [uv](https://docs.astral.sh/uv/), then run these from this folder:

```
uv sync
ollama pull nomic-embed-text
ollama pull qwen3.5:4b
uv run agent.py
```

## Screenshots

Output of the five test questions is in `screenshots/`.
