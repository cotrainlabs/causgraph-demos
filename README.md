# CausGraph Demos

Reproducible demonstrations of CausGraph event–state–action–emission workflows.
Each demo owns its configuration, prerequisites, tests, resource inventory and
setup/cleanup guide. Shared helpers belong in `shared/` only when genuinely reused.

## Catalog

| Demo | Purpose | Status |
| --- | --- | --- |
| [Multi-agent coding pipeline](demos/multi-agent-coding-pipeline/README.md) | Contribution review, feature requests, coding workers, human gates and consensus | Planning; not runnable yet |

## Layout

```text
causgraph-demos/
  shared/
  demos/
    multi-agent-coding-pipeline/
      README.md
      docs/SETUP.md
```

Each implemented demo will add `config/`, `definitions/`, `prompts/`, `workers/`,
`deployment/` and `tests/` as required. They are not implemented yet.

## Planned modes

- Local deterministic: real CausGraph and scripted workers with simulated GitHub
  events/operations. No paid model calls or cloud resources required.
- GCP live-agent: private server/workers, approved managed models and actual
  GitHub integrations, with an authenticated Workbench and human gates.

These are delivery targets, not completed qualification claims. Dependencies will
be pinned to tested versions/image digests. Evidence must distinguish simulations,
actual engine behavior and real model execution.

The application agents contribute to stays in a separate repository. Its incoming
changes cannot modify the trusted orchestration prompts, infrastructure or policy.
Core server and reusable SDK code remain in
[CausGraph](https://github.com/cotrainlabs/CausGraph).

Never commit credentials, private keys, cloud state or unredacted traces. Cloning
this repository does not provision resources or start paid model work.
