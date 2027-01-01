# Teardown note - 2027-01-01

**Task:** a shared rulebook rule that every agent obeys, and a note that proves where it came from.

**Best source:** https://agents.md/ - the open AGENTS.md format, used by over 60k open-source projects; GitHub's own write-up on 2,500+ repos; Addy Osmani's lesson on the same file. Free, plain Markdown, no tooling.

**Why this one:** it is the format our own `AGENTS.md` already follows, so the rule lands where every party reads first. Runner-up (a long policy document) lost: nobody reads it every session.

**Teardown:**
- Skeleton: one short file, plain Markdown, at the repo root; closest file wins; no schema.
- Numbers: keep it short - around 150 lines or fewer; long files bury the rule.
- What carries the quality: rules stated as commands ("do this, not that"), a clear boundary list of what never to do, and a one-line reason next to each rule.
- Structure: rule -> steps in order -> the template -> who does what -> what fails the gate.
- Look: table for the ledger, plain code block for the note fields.

**Dropped:** the coding-agent specifics (build and test commands) - we are not a code repo. No paid tool, no login-walled source.

**Copied into:** `process/reverse-engineer.md`, plus Law 6 in `AGENTS.md`, Gate 7 in `checks/qa-gates.md`.

**Checker:** Claude - open. Ask: is this really the best free source, and is the rule short enough to be obeyed every session?
