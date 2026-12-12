---
name: write-adr
description: Write an Architecture Decision Record (ADR) when the user makes or asks about a technical choice, such as picking a tool. Use when asked to write an ADR or document a decision.
---

# Write an ADR

1. Find the next number in `docs/adr/` (0001, 0002, ...). Create the folder if missing.
2. Create `docs/adr/NNNN-short-title.md` with these sections:
   - Title
   - Status (Proposed or Accepted)
   - Context: what problem are we solving? (2-4 sentences)
   - Decision: what did we choose?
   - Alternatives considered: at least two, and why not
   - Consequences: good and bad results
3. Use plain language. Keep it under one page.
4. End with the strongest argument AGAINST the decision.