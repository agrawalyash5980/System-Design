# Availability and Reliability

**Availability** is the fraction of time a system is up and able to serve requests.

**Reliability** is the system's ability to keep working **correctly** over time, including when parts of it fail.

The two overlap but aren't the same. A system that is up but returns wrong data is available but not reliable. A system that is down for planned maintenance every night may be reliable but isn't highly available.

Related terms:
- **Fault:** one component deviating from its spec, such as a disk dying or a process crashing.
- **Failure:** the system as a whole stops providing its service to users.
- **Fault tolerance:** the ability to keep faults from turning into failures.
- **Resilience:** the ability to absorb faults and recover quickly.

## Measuring availability

### Time-based

```
Availability = uptime / (uptime + downtime)
```

### Request-based

For large distributed systems, a partial outage affects some requests but not others, so availability is usually measured per request:

```
Availability = successful requests / total valid requests
```

### MTBF and MTTR

- **MTBF (mean time between failures):** how long the system runs, on average, before failing.
- **MTTR (mean time to repair/recover):** how long it takes, on average, to recover.

```
Availability = MTBF / (MTBF + MTTR)
```

There are two ways to raise availability: fail less often, or recover faster. In practice, cutting MTTR (with fast detection, automatic failover, and quick rollbacks) is often cheaper than pushing MTBF higher.

## The nines

Availability is commonly expressed as a number of nines.

| Availability | Downtime per year | Per month | Per week |
|---|---|---|---|
| 99% (two nines) | 3.65 days | 7.3 hours | 1.7 hours |
| 99.9% (three nines) | 8.8 hours | 43.8 minutes | 10.1 minutes |
| 99.95% | 4.4 hours | 21.9 minutes | 5 minutes |
| 99.99% (four nines) | 52.6 minutes | 4.4 minutes | 1 minute |
| 99.999% (five nines) | 5.3 minutes | 26.3 seconds | 6 seconds |

Each extra nine cuts allowed downtime by 10× and usually costs much more than the previous one. At four or five nines, humans can't respond fast enough; detection and recovery must be automated.

## SLIs, SLOs, and SLAs

| Term | What it is | Example |
|---|---|---|
| **SLI** (service level indicator) | A measured metric of service health. | Proportion of HTTP requests that return non-5xx within 300 ms. |
| **SLO** (service level objective) | An internal target for an SLI over a time window. | 99.9% of requests succeed within 300 ms over 30 days. |
| **SLA** (service level agreement) | A contract with customers, with penalties if missed. | 99.5% monthly availability, or customers get service credits. |

SLOs are normally stricter than SLAs, so the team notices and reacts before the contract is breached.

Good SLIs measure what users experience. Common ones:
- **Availability:** fraction of requests that succeed.
- **Latency:** fraction of requests faster than a threshold.
- **Freshness:** how up to date the returned data is.
- **Durability:** fraction of stored data that can be read back.

### Error budgets

An SLO of 99.9% means 0.1% of requests are **allowed** to fail. That allowance is the **error budget**.

- While budget remains, teams can ship features and take risks.
- When the budget is spent, the focus shifts to reliability work until it recovers.

This turns "how reliable should we be?" from an argument into a number. Aiming for 100% is a mistake: it is unattainable, extremely expensive, and users can't tell the difference beyond a point, because their own networks and devices fail more often than that.

## Combined availability

Systems are built from components, and component availabilities combine.

### In series (all must work)

When a request needs every component, multiply their availabilities:

```
A_total = A₁ × A₂ × … × Aₙ
```

```mermaid
flowchart LR
    U[Request] --> LB["Load balancer<br/>99.99%"] --> APP["App<br/>99.9%"] --> DB["Database<br/>99.9%"]
```

0.9999 × 0.999 × 0.999 ≈ **99.79%**: worse than any single component. Every dependency added in series lowers availability.

### In parallel (any one is enough)

When redundant copies exist and any one can serve the request, the system fails only if all fail:

```
A_total = 1 − (1 − A)ⁿ
```

```mermaid
flowchart LR
    U[Request] --> A1["App replica<br/>99%"]
    U --> A2["App replica<br/>99%"]
    U --> A3["App replica<br/>99%"]
```

Three replicas at 99% each: 1 − 0.01³ = **99.9999%**.

This assumes failures are **independent**. In reality, replicas often share a power supply, a network switch, a software version, or a configuration file, so they fail together. Redundancy only helps as much as failures are actually uncorrelated.

## Single points of failure

A **single point of failure (SPOF)** is any component whose failure takes down the whole system. Finding and removing SPOFs is the core of high-availability design.

Common SPOFs:
- One database primary with no failover
- One load balancer
- One data center or availability zone
- A DNS provider
- A shared configuration service or secret store
- One person who knows how to operate a system

## Redundancy and failover

**Redundancy** means having more than one of something. **Failover** means switching to a backup when the primary fails.

| Setup | How it works | Trade-offs |
|---|---|---|
| **Active-passive** (hot/warm/cold standby) | One node serves traffic; a standby takes over if it fails. | Simple. Standby capacity sits mostly idle. Failover takes time, and data written just before failure may be lost if replication is asynchronous. |
| **Active-active** | All nodes serve traffic at the same time. | Uses all capacity and fails over quickly. Harder: needs load balancing and, for writes, conflict handling. Each node must have spare capacity to absorb a failed peer's load. |

Standby temperature:
- **Hot:** running and in sync; takes over in seconds.
- **Warm:** running but not fully in sync or not fully sized; takes minutes.
- **Cold:** must be started and restored from backup; takes hours.

Failover itself needs care:
- **Detection:** heartbeats and health checks with timeouts. Too short causes false failovers; too long means long outages.
- **Split brain:** if the old primary is only unreachable, not dead, two nodes may both act as primary. This is prevented with consensus, quorums, or fencing (forcibly cutting off the old primary). See section 5.

## Failure domains

Redundancy should be spread across **failure domains**, the scope a single event can take out:

```mermaid
flowchart TB
    P[Process] --> M[Machine]
    M --> R[Rack: shared power and switch]
    R --> AZ["Availability zone: one or more data centers"]
    AZ --> REG[Region: a group of zones]
    REG --> G[Global: DNS, configuration, software bugs]
```

Replicas on the same rack don't survive a rack power failure. Replicas in one zone don't survive a zone outage. A common baseline is replicas across **three availability zones** in a region, with multiple regions for systems that must survive regional outages.

The widest failure domain is often not physical: a bad deployment or configuration change pushed everywhere at once can take down every replica. Staged rollouts and fast rollback defend against that.

## Common causes of failure

| Category | Examples | Defenses |
|---|---|---|
| **Hardware** | Disk, memory, power supply, or network card failures | Redundancy, replication, RAID, multi-zone deployment |
| **Software** | Bugs, memory leaks, unhandled edge cases, cascading failures | Testing, canary releases, timeouts, circuit breakers, bulkheads |
| **Human** | Bad configuration changes, mistaken deploys, accidental deletes | Automation, code review for config, staged rollouts, fast rollback, least privilege |
| **Dependencies** | A downstream service or third-party API goes down | Timeouts, retries with backoff, fallbacks, graceful degradation |
| **Load** | Traffic spikes, retry storms, thundering herds | Autoscaling, rate limiting, load shedding, backpressure |
| **Environment** | Zone or region outages, network partitions | Multi-zone and multi-region deployment |

Human error, especially configuration changes, causes a large share of real outages.

## Techniques for high availability

- **Eliminate SPOFs** with redundancy at every tier.
- **Spread across failure domains**: zones, then regions.
- **Automate detection and failover** with health checks and orchestration.
- **Graceful degradation:** when a non-critical dependency fails, keep the core working. An online store can still take orders if recommendations are down.
- **Load shedding:** under overload, reject some requests quickly rather than letting every request time out.
- **Timeouts, retries, and circuit breakers:** stop one slow dependency from tying up every thread. See section 7.
- **Safe deployments:** canary releases, feature flags, and automatic rollback.
- **Backups and disaster recovery,** tested regularly. A backup that has never been restored isn't known to work.
- **Chaos engineering:** inject failures deliberately (kill instances, add latency) to verify the system tolerates them.

## Disaster recovery: RPO and RTO

| Term | Question | Example |
|---|---|---|
| **RPO** (recovery point objective) | How much data can we afford to lose? | RPO of 5 minutes: at most the last 5 minutes of writes may be lost. |
| **RTO** (recovery time objective) | How long can we be down? | RTO of 1 hour: service must be restored within 1 hour. |

Lower RPO needs more frequent backups or synchronous replication. Lower RTO needs hot standbys and automated failover. Both cost more as they approach zero.

| Strategy | Typical RTO | Typical RPO | Cost |
|---|---|---|---|
| Backup and restore | Hours to days | Hours | Low |
| Pilot light (minimal core running in the second region) | Tens of minutes to hours | Minutes | Medium |
| Warm standby (scaled-down full copy) | Minutes | Seconds to minutes | Higher |
| Multi-site active-active | Near zero | Near zero | Highest |
