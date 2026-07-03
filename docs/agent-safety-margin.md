# Agent Safety Margin

An agent safety margin is the explicit gap between what an AI model might be capable of doing and what the product will allow, block, monitor, or prove.

## Five Layers

Capability:

- What the model can do.
- Which benchmarks, evaluations, or observed tasks support that claim.

Classifier:

- Which categories are blocked.
- Which categories are monitored.
- Which benign tasks may false-positive.

Entitlement:

- Which users, roles, plans, regions, or organizations can access a model.
- Which effort levels or capability tiers are allowed.

Runtime:

- Which files, repos, channels, devices, tools, MCP servers, browsers, shells, and cloud environments are in scope.
- Which actions require human approval.

Evidence:

- Which logs, artifacts, commands, diffs, citations, reviewer checks, and approvals remain after the agent finishes.

## Launch Principle

Do not describe only what the agent can do. Describe what it can do inside a boundary the team can explain, operate, and improve.

## Review Questions

- What capability does this unlock?
- What is blocked by default?
- What is allowed only with additional context or approval?
- Who can change the boundary?
- What event triggers rollback?
- What artifact proves the agent behaved acceptably?
