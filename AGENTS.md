# AGENTS.md — Token & Limit Efficiency Guidelines

## 1. Token & Context Conservation
- **Locate Before Reading**: Always use `grep`/`rg` or targeted line ranges (`StartLine`/`EndLine` under 150 lines) instead of reading entire files.
- **No Redundant Re-reads**: Do not re-read files or lines already seen in the current session unless modified.
- **Minimal Output**: Keep chat responses concise. Omit boilerplate, restatements of the prompt, and unnecessary summaries.
- **Filter Noisy Logs**: When fetching logs (e.g., Render API), always filter out repetitive polling lines (like `getUpdates`) before printing to stdout.

## 2. Tool & Execution Discipline
- **Batch Independent Calls**: Run independent read/search/check commands in parallel in a single turn.
- **Targeted Tests Only**: Run only the relevant test file or syntax check (`python3 -m py_compile`, `unittest tests/test_web_server.py`) rather than full-repo scans.
- **No Unrequested Refactors**: Only modify files directly required for the task. Preserve existing code and comments.

## 3. Project Invariants
- **No Emojis**: Never use emojis in code, UI, logs, commit messages, or chat responses.
- **Production-First**: No mock data, fake stats, or hardcoded secrets.
