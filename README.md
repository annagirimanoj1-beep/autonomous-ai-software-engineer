# Autonomous AI Software Engineering Agent (Demo)

> **Demo / learning project — sample tasks only.** Python rule-based core that simulates a junior software engineer workflow. No production LLM, no autonomous code execution on your machine, no deployed MCP server. LangGraph / LangChain / FastAPI / ChromaDB / Docker / Streamlit are **optional learning stubs/structure**, clearly labelled. Human approval is required before any generated code is accepted.

GitHub repository name: `autonomous-ai-software-engineer`

## What it does
User gives a task, e.g. *"Create a Python API for an expense tracker."*
1. **Planner Agent** — breaks task into smaller steps.
2. **Developer Agent** — generates proposed Python code from safe templates.
3. **Code Review Agent** — reviews code for bugs/quality (AST checks, TODOs, risky calls).
4. **Testing Agent** — generates tests; runs only in a controlled way (see safety).
5. **Documentation Agent** — generates technical documentation.
6. **Orchestrator Agent** — coordinates workflow (LangGraph-style state graph; optional LangGraph stub).

Features: multi-agent communication trace, human-in-the-loop approval, MCP-style tool registry, RAG-based code-documentation retrieval (local TF-IDF), automated test generation, code-quality evaluation, execution logs + error recovery.

## Tech stack (honest status)
| Technology | Purpose | Status in this demo |
|---|---|---|
| Python | Main language | ✅ Core, stdlib only |
| LangGraph | Multi-agent orchestration | ⚠️ Optional stub (`llm_integration.py`) |
| LangChain | LLM integration | ⚠️ Optional stub, no API calls |
| FastAPI | Backend | ⚠️ Optional structure (`api.py`) |
| MCP | Tool integration | ⚠️ MCP-style registry (`mcp_tools.py`), not deployed server |
| ChromaDB | Vector storage | ⚠️ Optional stub; local TF-IDF used instead |
| Pytest | Testing | ✅ Tests run with unittest/pytest |
| Docker | Isolated execution | ⚠️ `Dockerfile` provided, not required |
| Streamlit | Dashboard | ⚠️ Optional structure (`dashboard.py`) |

## Run
```bash
python agent.py --task "Create a Python API for an expense tracker"
python agent.py --task "Create a Python API for an expense tracker" --approve
python agent.py --ask "how does human approval work"
python agent.py --tools
python evaluation.py
python -m unittest discover -s tests -v
```
Without `--approve`, generated code is **proposed only** and not written to `generated/`.
With `--approve` (human approval), code + tests + docs are written to `generated/`.

## Safety
- Generated code is never executed automatically by the agent.
- Testing Agent generates tests; you run them yourself, ideally in Docker/isolated env.
- Review Agent flags risky patterns (`eval`, `exec`, `os.system`, `subprocess`, file deletion).

## Interview explanation
Orchestrator holds shared state → Planner decomposes → Developer proposes → Reviewer checks AST/quality → Tester generates tests → Documentation writes README → human approves/rejects → logs record every step for error recovery. RAG retrieves relevant docs before planning; MCP-style tools expose each capability with schemas.
