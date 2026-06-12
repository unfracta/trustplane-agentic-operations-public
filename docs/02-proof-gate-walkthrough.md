# 02. Proof Gate Walkthrough

This is the public version of the Agentic Operations proof-gate story.

## Demo Promise

Show that a deployment is allowed only when it carries valid signed approval
proof, and refused when the proof is missing, replayed, expired, tampered, or
bound to the wrong policy.

## The Gate Checks

At the deployment boundary, the gate performs lightweight checks:

1. proof is present
2. signature verifies
3. expected policy matches
4. proof has not expired
5. proof has not already been used
6. evidence hash is consistent

## Valid Proof

Expected outcome:

1. strict verification passes
2. expected policy matches
3. replay check passes
4. deployment can continue
5. audit event is emitted

See [gate-pass.json](../examples/evidence/gate-pass.json).

## Missing Or Invalid Proof

Expected outcome:

1. gate fails closed
2. deployment does not run
3. refusal reason is explicit
4. audit event is emitted

Examples:

1. [missing-proof-refusal.json](../examples/evidence/missing-proof-refusal.json)
2. [replay-refusal.json](../examples/evidence/replay-refusal.json)
3. [wrong-policy-refusal.json](../examples/evidence/wrong-policy-refusal.json)

## The Critical Design Choice

The deployment path should stay fast.

TrustPlane verifies the proof at the gate. Heavier audit analysis happens
outside the CI/CD critical path.

The model is:

> fast fail-closed verification in the pipeline, continuous audit evidence
> outside the pipeline.
