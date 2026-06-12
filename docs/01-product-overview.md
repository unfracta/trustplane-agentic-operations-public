# 01. Product Overview

TrustPlane Agentic Operations is a proof gate for high-risk operational change.

The first concrete use case is deployment:

> No valid proof, no deployment.

```mermaid
flowchart LR
  A["Agent or automation proposes change"] --> B["Existing control approves"]
  B --> C["TrustPlane signs approval proof"]
  C --> D["Deployment gate verifies proof"]
  D --> E{"Valid proof?"}
  E -->|"yes"| F["Deployment continues"]
  E -->|"no"| G["Deployment refused"]
```

## The Problem

Operational automation is moving faster than traditional review processes.

Teams need a way to prove that a specific action was approved before execution,
especially when that action is initiated by automation, runbooks, or AI-assisted
systems.

Typical risk areas:

1. production deployments
2. rollbacks
3. access changes
4. incident actions
5. privileged automation

## The Approach

TrustPlane does not decide operational policy.

It proves that the existing control system approved this specific action, then
verifies that proof at the execution boundary.

The execution boundary should answer:

1. Was this action approved?
2. Was it approved under the expected policy?
3. Is the proof still valid?
4. Has the proof already been used?
5. Has the proof or evidence been tampered with?
6. Can audit evidence be exported?

## What This Is

1. A signed approval-proof gate for operational change.
2. A way to block high-risk actions before execution.
3. A source-free evaluator path for design partners.
4. A practical first proof point for automated deployment control.

## What This Is Not

1. Not a CI/CD replacement.
2. Not an ITSM replacement.
3. Not IAM.
4. Not KMS, HSM, or key custody.
5. Not release orchestration.
6. Not a generic AI governance dashboard.
7. Not a public source release.

## Why It Matters

The value is not another deployment step.

The value is being able to prove:

> This specific operational action was allowed or refused under the correct
> approval policy, at the execution boundary, with evidence that can be reviewed
> later.
