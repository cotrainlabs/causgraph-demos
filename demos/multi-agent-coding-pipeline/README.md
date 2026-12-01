# Multi-agent coding pipeline

**Planning only: this demo is not runnable yet.**

CausGraph will coordinate a public application repository's contributions:

1. Signed GitHub PR intake and exact-revision reconciliation.
2. Concurrent quality and behavior assessments.
3. Project-fit assessment with human escalation.
4. Completion planning and human-approved budgets.
5. Bounded development packages in isolated workers.
6. Independent verification and revision-bound consensus.
7. Human-approved merge, independently confirmed from GitHub.

Document-only feature requests additionally pass through clarification, exact
specification approval and proposal merge before a separately approved
implementation plan. Proposal and implementation PRs retain their own identities
and link to one feature.

## Planned Google Cloud model roster

| Model | Role |
| --- | --- |
| Gemini 3.8 Flash | Behavior, scope and bounded coding |
| Claude Sonnet 5.5 | Quality and primary coding |
| Gemini 4 Argon | Planning and independent review |
| Gemini 3.5 Flash-Lite | Optional intake/routing, disabled by default |
| Claude Opus 5.5 | Optional escalation, disabled by default |

Catalog visibility does not establish project access. Verify enablement, terms,
identity permissions, endpoint availability, quota and paid-call authorization.

See [the setup guide outline](docs/SETUP.md). Both local deterministic and GCP
live-agent profiles are planned. The target application repository is separate;
no application repository, workers or cloud resources were created by this layout.
