# Learning log: AI-assisted engineering vs vibecoding

One entry per stage: what vibecoding would do, what we did instead, and what the check caught.
Each change also gets your two-sentence explain-back before it's committed.

## Lesson 0: the definitions (2026-12-03)

- **Vibecoding** (term coined by Andrej Karpathy, Feb 2025): describe what you want, accept what the AI writes, don't read
  the changes, paste errors back until it runs. Fine for throwaway prototypes. Its defining trait: **nobody understands or
  checks the code.**
- **AI-assisted engineering:** the same tools, but the engineer owns 4 things:
  1. **Intent:** a written spec with acceptance criteria, *before* prompting.
  2. **Context:** project rules and decisions the AI works from (CLAUDE.md, ADRs), not just chat history.
  3. **Verification:** tests and CI decide whether the AI's code is right, not "it runs on my screen".
  4. **Judgment:** small changes, each reviewed and explainable by you.
- **The test:** *"Could I defend every line in a code review, and would I know if it broke tomorrow?"* If not, it's
  vibecoding.
- **Why it matters for CAD:** a copilot that's *roughly* right about geometry is wrong. Exactness has to come from code
  and tests, not from the model's confidence.

## Lesson 1: spec before prompts (2026-12-04)

- **Who did what:** Codex took the technical lead on drafting the spec, and Seon reviewed the decisions and practised
  explaining them back. Claude questioned the draft and applied the prototype-driven changes. The spec is **not**
  presented as something Seon authored alone.
- **What writing it forced:** about a dozen decisions a one-line prompt would have left to the model, for example the
  closed flag over "looks closed", exact vertex equality with no snapping, no rounding in the data, inclusive limits, and
  layers listed even when every shape is skipped.
- **Honesty about the tests:** the acceptance cases sit in the shared spec, so both builds can see them. They are
  visible tests, not a held-out set, and the comparison is a case study, not proof.
- **Versioning:** "frozen" means both builds target the same version; a real mistake gets fixed and versioned, never
  preserved.

### Caught before any code (2026-12-03, ~20:15)
- **What happened:** Claude's write tool reported "file created successfully" for `docs/PRD.md`, but the file on disk was
  **0 bytes**. Seon had Codex review the workspace, and Codex caught it. Cause not confirmed; the auto-format hook that runs
  after every edit is the suspect.
- **Vibecoding would have:** trusted the "success" message and started building against a spec that didn't exist.
- **What we did:** checked the actual file (`wc -c`), rewrote it, re-checked the size and hashed it.
- **Lesson:** an AI saying "done" is a claim, not evidence. Check the artifact itself. A second, independent AI reviewer
  (Codex) is a cheap way to catch the first one's mistakes.
- **Spec rule added (Seon):** "frozen" means both builds use the same version; contradictions get fixed and versioned for
  both, never kept.

## Lesson 1b: front end first, as a spec tool (2026-12-04, ~02:15)

- **Decision (Seon + Codex):** prototype the UI before the back end, using Stitch, with labelled sample data. The UI
  computes nothing.
- **Vibecoding would have:** asked a tool for "the whole app with all the logic", got area maths buried in front-end code,
  and shipped it.
- **What we did:** a visual prototype only, then checked every screen against the spec.
- **What it caught:**
  - **G1:** the screen shows "Unsupported type (LINE)", but our JSON contract has no field for the type name. A contract
    bug found before a line of back-end code.
  - The generator also **invented** recovery advice in the error messages and a 16-colour palette nobody asked for.
- **Lesson:** a prototype is a cheap way to find spec gaps. Generated output is a proposal, so every addition gets a
  keep-or-reject decision.
- **Vendor line worth quoting:** Stitch's own terms say "You're the Driver", and that you must verify AI-generated
  suggestions.
