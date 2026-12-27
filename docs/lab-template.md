# Lab XX — Topic

Use this template when creating a lab. Record actual observations separately from expected outcomes, and leave incomplete work clearly identified.

## Overview

Describe the scenario, scope, and intended outcome.

## CKA curriculum competencies

Link the relevant competencies in the [curriculum tracker](curriculum-tracker.md) and the [official curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md).

## Learning objectives

List the specific skills to practise and verify.

## Prerequisites

List required knowledge, tools, cluster access, and setup.

## Lab environment

Record Kubernetes version, cluster topology, context, namespace, components, and any relevant differences from the exam environment.

## Guided exercises

Describe repeatable steps with commands and manifests. Capture observations and distinguish any unfinished steps.

## Verification commands and expected outcomes

For each objective, provide commands and expected outcomes. Record actual results and discrepancies as they occur.

## Troubleshooting scenarios

Introduce applicable faults or symptoms. Document investigation, root cause, remediation, and verification; preserve any observed results.

## Independent exam-style exercises

Provide repeatable tasks and success criteria without solution commands. Keep these exercises separate from solutions so they can be repeated to practise command recall.

## Cleanup

Document how to remove lab resources and restore any changed context or cluster settings.

## Lessons learned

Record observations, mistakes, useful commands, and remaining practice.

## References

Link official documentation and other sources used.

## Recommended directory structure

```text
labs/XX-topic/
├── README.md
├── exercises.md
├── solutions.md
└── manifests/
```

Keep independent tasks in `exercises.md` and answers in `solutions.md`; use `README.md` for the lab guide and `manifests/` for reusable resources. Create these when the lab has content, not as empty placeholders.
