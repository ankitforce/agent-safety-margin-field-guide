# Agent Tasks

## Task 1: Draft A Safety-Margin Record

Input:

- Agent name.
- Intended users.
- Model and effort levels.
- Tools and workspaces.
- Risky tasks.
- Evidence requirements.

Output:

- A completed safety-margin record following `schemas/agent-safety-margin-record.schema.json`.
- A short list of missing evidence.

## Task 2: Review Launch Readiness

Input:

- A proposed safety-margin record.

Output:

- Pass/fail status for each checklist section.
- Top three launch blockers.
- Smallest next action for each blocker.

## Task 3: Triage A Jailbreak Or Policy Bypass

Input:

- Description of the bypass.
- Affected model or tool.
- Reproduction status.
- Disclosure status.

Output:

- Capability-gain assessment.
- Breadth assessment.
- Weaponization assessment.
- Discoverability assessment.
- Recommended escalation path.
