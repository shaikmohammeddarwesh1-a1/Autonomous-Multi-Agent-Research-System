# Autonomous Multi-Agent Research System
AI-assisted learning prototype inspired by [Padho with Pratyush](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week5/multiagent). Independently generated starter code, not a copy of the instructor's implementation.

A LangGraph workflow plans a search, retrieves web results, drafts a cited answer and reviews it once. Uses Groq and DuckDuckGo. MCP, Langfuse and security evaluation are planned, not implemented.

## Run
Python 3.11+, install requirements, set GROQ_API_KEY in your environment, then run `python main.py "your research question"`.
External results are untrusted. Review citations manually. Not yet end-to-end tested.
