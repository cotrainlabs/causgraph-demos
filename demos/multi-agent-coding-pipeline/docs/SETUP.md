# Replication setup — delivery outline

No executable setup/deployment artifacts are available yet. This guide will be
expanded alongside implementation and verified from a clean environment.

## Common preparation

Define the target project charter, application repository, acceptance criteria,
human authorities and spending limits. Pin compatible CausGraph/SDK/Workbench
releases. Validate actual MCP capabilities before installing a workflow. Supply
only secret references to configuration; never put tokens in prompts or git.

## Local deterministic

Provide a Docker/qualified Podman profile with actual CausGraph and connected UI,
authenticated loopback access, isolated persistent state, deterministic workers
and a signed GitHub simulator/local Git fixture. Exercise ready contributions,
repair loops, feature-request clarification, stale approvals, restarts and lost
acknowledgements. Default local mode requires no model/cloud credentials and
must not execute arbitrary untrusted code on the developer host.

## GCP live agents

Provide reviewed configuration for private CausGraph/MCP, private workers,
HTTP/Pub/Sub tasks/results, a durable worker inbox, isolated coding execution and
a signed public webhook receiver. The public Workbench requires login.

Verify all required model access before live activation. Configure dedicated
workload identities and Secret Manager. A selected-repository GitHub App and
trusted broker issue restricted credentials; no App key or merge credential is
exposed to a model or untrusted tests. Optional models remain off by default.

Separate approvals cover cloud provisioning, paid model tests, workflow
installation, public intake and human-authorized merge. Existing shared services
and unrelated connector entries must be preserved.

## Operations and acceptance

Document AI-led draft creation and circuit inspection; install/test/live decisions;
role outputs, instance history, delivery receipts and usage; pause/resume,
restart recovery, isolated reset and inventory-checked cleanup.

Publish only sanitized, version-bound evidence. Distinguish actual engine tests,
simulated GitHub/model results and live provider effects. A clean-room run of each
mode is required before claiming the demonstration is replicable.
