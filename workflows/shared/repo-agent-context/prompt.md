# Prompt: generate the repository map

You are indexing the repository at `{{REPO_PATH}}` for coding agents. This is a separate documentation task, not the context-loading step that happens at the start of normal coding sessions.

Produce or refresh `CODEBASE.md` with: repository type, tech stack (tool, version and source-of-truth file), folder map, entry points, how to run tests and static checks, known conventions per area, and known gaps.

Rules:
- Read the repository but do not change source code or other documentation. Write only `CODEBASE.md`.
- Cite the source file for every version or claim.
- Do not include secrets, real account identifiers, private hostnames or company-specific infrastructure details. Use placeholders.
- Mark any invented example as fictitious. Do not present guesses as repository facts.
- Start the file with: "Auto-generated on {{DATE}}. Do not edit manually."
