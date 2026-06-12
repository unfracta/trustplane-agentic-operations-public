# 06. Review Checklist

Use this checklist when reviewing TrustPlane Agentic Operations.

## Product Fit

1. Is the deployment boundary a real control point?
2. Would a proof gate fit into existing CI/CD workflows?
3. Does the model complement existing approval systems?
4. Are the refusal cases useful rather than noisy?

## Gate Behaviour

1. Valid proof passes.
2. Missing proof fails.
3. Expired proof fails.
4. Replayed proof fails.
5. Wrong-policy proof fails.
6. Tampered proof fails.

## Audit Behaviour

1. Gate verification remains fast.
2. Audit evidence is emitted as structured data.
3. Audit export does not require unbounded memory.
4. Monitoring can happen through existing logging/SIEM systems.
5. Retention remains enterprise-owned.

## Boundary Clarity

TrustPlane should not be reviewed as:

1. CI/CD replacement
2. ITSM replacement
3. IAM replacement
4. release orchestration platform
5. generic agent platform
6. hosted governance dashboard
