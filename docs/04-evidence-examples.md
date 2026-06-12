# 04. Evidence Examples

These examples are sanitized evidence shapes for the Agentic Operations proof
gate.

They are included to show reviewable output, not implementation source.

## Included Examples

1. [Gate pass](../examples/evidence/gate-pass.json)
2. [Missing proof refusal](../examples/evidence/missing-proof-refusal.json)
3. [Replay refusal](../examples/evidence/replay-refusal.json)
4. [Wrong-policy refusal](../examples/evidence/wrong-policy-refusal.json)
5. [Audit tail sample](../examples/evidence/audit-tail-sample.jsonl)

## What To Look For

In a successful gate report:

1. `gate.pass` is `true`
2. expected policy matches
3. proof verification passed
4. replay status is clean
5. evidence hashes are present

In an expected refusal:

1. `gate.pass` is `false`
2. deployment status is `blocked`
3. refusal reason is explicit
4. audit emission remains visible

## Review Goal

A reviewer should be able to answer:

1. What action was attempted?
2. What policy was expected?
3. Why did the gate pass or fail?
4. Was the decision recorded for later review?
