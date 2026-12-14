---
name: proofed-verify
description: Use before a coding agent claims a repository task is done. Require current-code evidence, reject stale receipts, and preserve the next legal action after interruption.
---

# Proofed verification gate

Use this skill when a repository task is about to be called complete, or when a
user asks whether an agent's completion claim has current evidence.

1. Work from the repository root. Check for the `proofed` command and
   `.proofed.yml`. If either is absent, report that the gate has not run.
   Ask before installing (`python -m pip install --pre proofed-agent`) or
   opting in (`proofed init`). Stop if either is still missing. Never replace
   an existing configuration.
2. If reviewing an existing receipt, run `proofed check-receipt RECEIPT --current .`
   with its actual path. Report the result without starting a new run.
3. For a task, run `proofed status`. If it reports no active run, review
   `.proofed.yml` first. If tests are required but no command is configured,
   stop and request the test command. Otherwise start with `proofed run .`.
   If a run is already active, confirm the intent matches the task and follow
   its next action. Stop on a mismatch or HOLD. Do not repeat a failed path
   without new evidence.
4. Before claiming completion, run `proofed verify`. If test evidence is
   missing, review the configured commands and run `proofed verify --run-tests`
   only when appropriate and authorized.
5. On `PASSED`, use the printed receipt path in
   `proofed check-receipt RECEIPT --current .`. Report completion only if
   the check succeeds. A later code change requires fresh evidence.
6. Never treat a host hook as unbypassable, a signed receipt as proof of
   correctness, or a missing configuration as permission to silently enforce.
