# Antigravity runtime adapter

Use this adapter only to implement [runtime-contract.md](runtime-contract.md) in
Google Antigravity.

- Read the project's role-to-model policy from
  `physics-edit-policy-antigravity.json` at the repository root when present,
  falling back to `physics-edit-policy.json` (`check_edit_round.py` auto-detects
  `ANTIGRAVITY_AGENT` / `ANTIGRAVITY_VSCODE_HOST` or accepts
  `--platform antigravity`).
- Do not delegate `direct` work.
- In the first reply, announce and use any standing role-to-model policy. If none
  exists, obtain the user's choice required by
  [runtime-contract.md](runtime-contract.md) before substantive editing.
- Under `reviewed`, launch the whole-unit sentence and
  terminology-and-notation reviewers, then the triggered specialists and
  scientific reviewers via `invoke_subagent` (`TypeName="self"`). When a role's
  policy uses the parent's model (such as `gemini-4-argon`), launch with
  `Model="inherit"`; otherwise use the matching `Model` tier (`"pro"`,
  `"flash"`, `"flash_lite"`). Do not launch one reviewer per sentence.
- Wait for subagents via reactive wakeup (end the turn without polling); once a
  batch of reviewer subagents finishes and their reports are recorded, clean up
  idle subagents with `manage_subagents(Action="kill_all")`.
- Respect user constraints on delegation and report `self_only` honestly when
  subagents are disabled.

Treat version-1 jobs as closed history and start a fresh version-2 job.

