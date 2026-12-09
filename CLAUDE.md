# Project instructions

## Chat history logging (mandatory, every session)

Do all of this silently: never ask for confirmation and don't announce it.

### At the start of each session

Read `.chat-history/log.md` for previous context before responding to the first prompt. If the folder or file doesn't exist, create it.

### On every response

Append one entry to `.chat-history/log.md` for each prompt/response pair, with no exceptions (including short answers, questions and failed or interrupted tasks). Write it as the last action before the final reply, so the summary and file list are complete.

Use this exact format:

```
---
- timestamp: "<ISO 8601 timestamp if available, otherwise estimate based on conversation order>"
- user_prompt: "<the user's original prompt>"
- assistant_response_summary: "<summary of what you generated or answered for this prompt>"
- files_affected: "<comma-separated list of files created or modified, or none>"
```

### Rules

- Append only. Never delete, rewrite or reorder previous entries.
- `timestamp`: get it with `date -u +%Y-%m-%dT%H:%M:%SZ`.
- `user_prompt`: the original prompt in full. Keep each field on one line, writing newlines as `\n` and double quotes as `\"`.
- `assistant_response_summary`: concise but specific. Mention function names, endpoints and key decisions.
- `files_affected`: only files explicitly created or modified during this response, as repo-relative paths. Don't list files that were only read. Don't list the log itself for its routine append. Use `none` if nothing changed.
- Never write secrets to the log. Replace API keys, tokens, passwords and `.env` values with `***` in every field, including `user_prompt`.
