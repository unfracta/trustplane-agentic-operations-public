# 03. Audit And Monitoring

Continuous audit evidence should not slow deployment pipelines.

TrustPlane Agentic Operations separates the fast gate decision from slower audit
review.

## In The Pipeline

The gate should do only what is needed before execution:

1. verify the signed proof
2. check policy
3. check expiry
4. check replay status
5. emit a structured evidence event
6. fail closed when proof is invalid

## Outside The Pipeline

Audit and monitoring should happen through the enterprise's existing logging and
monitoring systems:

1. JSONL audit stream
2. export job
3. tail sample
4. SIEM or log-shipper ingestion
5. alerting owned by the enterprise
6. retention owned by the enterprise

## Evidence Fields

Useful audit events should include:

1. decision ID
2. approval ID
3. action type
4. environment
5. policy ID and version
6. execution status
7. refusal reason
8. replay, expiry, tamper, or wrong-policy indicators
9. payload/evidence hashes
10. recorded timestamp

## Memory And Retention Boundary

TrustPlane should not require unbounded in-memory audit history.

The product should emit exportable, mineable, tail-able evidence while leaving
long-term retention, storage, alerting, and compliance archive responsibilities
with the enterprise.

See [audit-tail-sample.jsonl](../examples/evidence/audit-tail-sample.jsonl).
