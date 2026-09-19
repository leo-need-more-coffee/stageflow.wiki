# StageFlow

A framework for describing and running JSON-defined pipelines: a graph of
nodes, user-defined stages, an immutable data frame, CEL expressions, retry
and block-scoped `try/except`, parallel branches, nested pipelines.

```bash
pip install stageflow-framework
```

Requires Python 3.11+ (the `common-expression-language` CEL binding does).

## Where to start

| Page | What it covers |
|---|---|
| [Quick start](Quick-Start) | installing, writing a stage, running a pipeline |
| [Node types](Node-Types) | the eight node types and their fields |
| [Data model](Data-Model) | the frame, argument buckets, outputs |
| [Expressions](Expressions) | CEL, the `.$` suffix, the `vars` namespace |

## Reference

| Page | What it covers |
|---|---|
| [The entry node](Entry-Node) | graph start and initial variables |
| [Parallel branches](Parallel-Branches) | concurrency, merge rules, cancellation |
| [Errors](Errors) | `retry` per node, `try`/`except` per region |
| [Variable typing](Variable-Typing) | gradual typing, static and runtime checks |
| [Session control](Session-Control) | stop/pause/resume, user input, snapshots |
| [Step debugging](Step-Debugging) | stopping between nodes, editing the frame |
| [Built-in stages](Built-in-Stages) | what ships with the package |
| [Stage specification](Stage-Specification) | the YAML docstring contract |
| [Schema and stage specs](Schema-And-Stage-Specs) | JSON Schema and editor metadata |

## Development

| Page | What it covers |
|---|---|
| [Releasing](Releasing) | tag-driven publishing to PyPI |

Source and issues: [github.com/leo-need-more-coffee/stageflow](https://github.com/leo-need-more-coffee/stageflow)
