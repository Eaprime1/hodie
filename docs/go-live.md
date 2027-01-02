# Catena Recensionis — going live in hodie

The review chain (hodie PR 179) runs dry until the owner turns it on. This page is the hodie checklist.
Merge PR 179 first, and PR 180 too: PR 180 gives the older review the prompt it needs while the chain is dry.

## What the owner does

1. Merge PR 179 (and PR 180), so the chain's rules run from main.
2. Check that `CLAUDE_CODE_OAUTH_TOKEN` is current. It was replaced on 2027-01-02.
3. Set the repository variable `REVIEW_CHAIN_LIVE` to `true` (Settings, Secrets and variables, Actions, Variables).
4. Optional: add `COPILOT_REVIEW_TOKEN` (fine-grained, pull requests: write) for the Copilot fallback.

## What changes when the variable flips

- `claude-code-review.yml` stops running. Ask for the paid review with the `recensio` label instead of `ai-review`.
- Gate 1 and gate 2 call Claude. Gate 3 (`omega`) stays the owner's label.
- The Latin cue record keeps logging every `^^^` lexeme call. `auto-finalize.yml` does not read `alpha` or `omega` yet.

## To go back

Set `REVIEW_CHAIN_LIVE` to anything else. The chain runs dry again and the older review returns.

---
∰ 20270102112901000
