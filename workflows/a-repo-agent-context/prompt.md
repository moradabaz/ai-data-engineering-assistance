# Prompt: generate the agent repo map

You are indexing the repository at {{REPO_PATH}} for other coding agents.

Produce `CODEBASE.md` with: Type, Tech stack (tool, version, source of truth file), Folder map, Entry points, How to run tests and static checks, Known conventions per area, Known gaps.

Rules:
- Read only. Do not modify any file except writing CODEBASE.md.
- Cite the source file for every version or claim.
- Do not include secrets, account identifiers or hostnames. Use placeholders.
- Start the file with: "Auto-generated on {{DATE}}. Do not edit manually."
