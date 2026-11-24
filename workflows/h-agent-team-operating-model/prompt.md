# Prompt: coding session launch

Line 1: Tasks #{{CARD_NUMBER}}
Card: {{CARD_URL}}
Goal: {{GOAL}}
Approved plan: {{PLAN}}
Test command: {{TEST_COMMAND}}
Branch from {{INTEGRATION_BRANCH}}, PR base {{INTEGRATION_BRANCH}}.

Rules:
- Implement only the approved plan. Surgical changes.
- Open the PR with #{{CARD_NUMBER}} in the title and the card link in the body. Put the PR link on the card.
- Fix every review-bot finding on the same branch until the bot reports 0 on the current HEAD, and resolve every thread.
- Never merge, never deploy, never set tokens or secrets in the environment.
