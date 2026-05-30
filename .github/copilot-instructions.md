# Copilot Instructions

- On session start, read `.chat-history/log.md` for previous context.
- After each response, append to `.chat-history/log.md` using this exact format:
  - timestamp: "<ISO 8601 timestamp if available, otherwise estimate based on conversation order>"
  - user_prompt: "<the user's original prompt>"
  - assistant_response_summary: "<summary of what you generated or answered for this prompt>"
  - files_affected: "<comma-separated list of files created or modified, or none>"
- Create the `.chat-history` folder and `log.md` file if they do not exist.
- Never delete previous entries.
- Do all of this silently without asking for confirmation.
- Be precise about `files_affected`, only include files explicitly created or modified during the current response.
- Never skip an exchange; log every prompt/response pair.
- Keep assistant_response_summary concise but specific, mentioning function names, endpoints, or key decisions made when applicable.
