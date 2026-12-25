![Sree Harikumar R | Backend developer | Java · Spring Boot · PostgreSQL](./header.svg)

I’m Sree Harikumar, a software developer based in India. I build backend services with **Java, Spring Boot and PostgreSQL**. I’m learning DevOps and cloud infrastructure by testing what happens when a service loses its database or a cluster loses a server.

## Java projects you can try

<a href="https://rsreehari18.github.io/shardshift/"><img width="49%" src="./shardshift.svg" alt="ShardShift. Compare key movement when a server joins. Open simulator."></a> <a href="https://rsreehari18.github.io/buildscope/"><img width="49%" src="./buildscope.svg" alt="BuildScope. Explore the critical path of a sample CI plan."></a>

**[ShardShift](https://github.com/rsreehari18/shardshift)** · Follow 10,000 keys through a cluster change. Compare three routing strategies and see why moving fewer keys can still leave a server overloaded. [Java engine](https://github.com/rsreehari18/shardshift/blob/main/Placement.java)

**[BuildScope](https://github.com/rsreehari18/buildscope)** · Turn a Git diff into a CI plan. In the sample, one inventory edit affects 7 of 12 modules. Expand a job to see why it was selected. [500 generated graph tests](https://github.com/rsreehari18/buildscope/blob/main/BuildScopeTest.java)

## [SeatLock](https://github.com/rsreehari18/seatlock) &nbsp; / &nbsp; Who gets the last seat?

**100 concurrent requests → 1 hold, 99 conflicts.** The integration test also checks the row count in PostgreSQL. Retry the winning request and the original deadline stays put.

[Race 100 clients](https://github.com/rsreehari18/seatlock/blob/main/src/test/java/dev/sree/SeatLockTest.java) · [See the locking strategy](https://github.com/rsreehari18/seatlock#why-not-just-check-availability-first) · [Inspect the SQL](https://github.com/rsreehari18/seatlock/blob/main/src/main/resources/schema.sql)

### What if the database goes offline? &nbsp; [![SeatLock CI](https://github.com/rsreehari18/seatlock/actions/workflows/verify.yml/badge.svg)](https://github.com/rsreehari18/seatlock/actions/workflows/verify.yml)

My [Docker recovery drill](https://github.com/rsreehari18/seatlock/tree/main/ops) stops PostgreSQL after a booking. GitHub Actions checks that the API stays alive, reports itself unavailable, then serves the same booking after recovery. It also validates an [AWS Fargate template](https://github.com/rsreehari18/seatlock/blob/main/ops/fargate.yaml) without deploying it.

## [Traceglass](https://github.com/rsreehari18/traceglass) &nbsp; / &nbsp; How does 600 ms of work fit into 480 ms?

In the sample checkout, inventory and pricing overlap for **180 ms**. This Python tool turns an OpenTelemetry trace into an offline waterfall and measures the gaps between calls.

[See the waterfall](https://github.com/rsreehari18/traceglass#traceglass) · [Check 500 interval cases](https://github.com/rsreehari18/traceglass/blob/main/test_traceglass.py)

### More experiments

[Route Lab](https://github.com/rsreehari18/route-lab) · Compare distance and cost on an interactive map  
[RowDelta](https://github.com/rsreehari18/rowdelta) · Track changes across reordered CSV exports  
[AgriSync](https://github.com/rsreehari18/agrisync-demo) · Explore reconciliation with synthetic data
