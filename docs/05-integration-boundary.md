# 05. Integration Boundary

TrustPlane Agentic Operations is designed to sit beside existing operational
systems, not replace them.

## Existing Systems Stay In Place

The enterprise keeps:

1. CI/CD system
2. change-management process
3. approval workflow
4. identity and access controls
5. secrets and key infrastructure
6. logging and monitoring stack

## TrustPlane Role

TrustPlane adds:

1. signed approval proof
2. execution-boundary verification
3. refusal when proof is invalid
4. evidence that can be exported and reviewed

## First Integration Shape

The first public review path is GitHub Actions style:

```mermaid
flowchart LR
  A["Workflow job"] --> B["TrustPlane proof gate"]
  B --> C{"Proof valid?"}
  C -->|"yes"| D["Deployment step runs"]
  C -->|"no"| E["Job fails before deployment"]
```

This is a review path, not a GitHub Marketplace action claim.

## Production Readiness Questions

Reviewers should pressure-test:

1. where approval proof is produced
2. where replay state is stored
3. how proof is passed to the gate
4. how audit events are shipped
5. how keys are distributed and rotated
6. how failure modes are handled
