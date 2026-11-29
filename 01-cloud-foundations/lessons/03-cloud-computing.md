# Lesson 03 — Cloud Computing

## Definition
Cloud computing provides on-demand access to a shared pool of configurable computing resources that can be rapidly provisioned and released.

## Essential characteristics (NIST SP 800-145)
- On-demand self-service: provision resources without provider staff intervention.
- Broad network access: access through standard network mechanisms; not necessarily public internet access.
- Resource pooling: dynamically allocate shared resources with appropriate tenant isolation.
- Rapid elasticity: increase or decrease capacity to match demand.
- Measured service: monitor and report resource consumption.

## Scaling
- Vertical scaling: change the capacity of an individual instance (up/down).
- Horizontal scaling: change the number of instances (out/in).
- Elasticity: adjust capacity to changing demand.
- Auto Scaling: automate capacity adjustment using policies and metrics.

For ideal evenly distributed workloads, N = ceil(R / (C × U)), where R is requests per second, C is tested per-instance capacity, and U is target utilization. For 1000 req/s, 200 req/s per instance and 80% target utilization, N = 7. Validate assumptions with load tests.

## Deployment models
Public cloud serves multiple customers; private cloud is exclusive to one organization; hybrid cloud integrates distinct cloud environments; community cloud serves organizations with shared concerns. Multi-cloud is a strategy involving multiple providers.

## Cost and responsibility
Pay-as-you-go charges depend on service-specific meters, not necessarily application traffic. Running EC2 instances may incur compute charges even without requests. Stopping an instance does not necessarily eliminate storage or other charges. Compare total cost of ownership rather than assuming cloud is always cheaper. Cloud does not automatically fix inefficient code, database bottlenecks, security or availability.

## Troubleshooting workflow
Observe latency, errors and throughput; inspect CPU, memory, I/O and connections; identify expensive queries and locks; optimize and measure; scale where justified. PostgreSQL tools include pg_stat_statements, pg_stat_activity and EXPLAIN ANALYZE (which executes the statement). Read replicas primarily scale reads. During incidents, temporary capacity increases may be necessary before root-cause analysis is complete.

## Local lab — Manual horizontal scaling
Create `compose.yaml`:

```yaml
services:
  backend:
    image: nginx:alpine
```

```bash
docker compose up -d --scale backend=1
docker compose ps
docker compose up -d --scale backend=3
docker compose ps
docker compose up -d --scale backend=1
docker compose ps
docker compose down
```

This demonstrates manual container provisioning, not a full cloud or automatic scaling system. No load balancer is configured.

## Acceptance criteria
- [ ] Observe one, three, then one running container.
- [ ] Explain scale-out versus scale-in and why this is not Auto Scaling.
- [ ] Save command output in the lab README.
- [ ] Remove lab containers.

Lab execution has not been verified.
