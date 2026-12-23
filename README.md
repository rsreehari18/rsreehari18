![Sree Harikumar R | Backend developer | Java · Spring Boot · PostgreSQL](./header.svg)

I’m Sree Harikumar, a software developer based in India. I build backend services with **Java, Spring Boot and PostgreSQL**. My favorite tests start with two requests arriving at exactly the wrong time.

## [SeatLock](https://github.com/rsreehari18/seatlock) &nbsp; / &nbsp; Who gets the last seat?

**100 concurrent requests → 1 hold, 99 conflicts.** The integration test also checks the row count in PostgreSQL. Retry the winning request and the original deadline stays put.

[Race 100 clients](https://github.com/rsreehari18/seatlock/blob/main/src/test/java/dev/sree/SeatLockTest.java) · [See the locking strategy](https://github.com/rsreehari18/seatlock#why-not-just-check-availability-first) · [Inspect the SQL](https://github.com/rsreehari18/seatlock/blob/main/src/main/resources/schema.sql)

## [Traceglass](https://github.com/rsreehari18/traceglass) &nbsp; / &nbsp; How does 600 ms of work fit into 480 ms?

In the sample checkout, inventory and pricing overlap for **180 ms**. This Python tool turns an OpenTelemetry trace into an offline waterfall and measures the gaps between calls.

[See the waterfall](https://github.com/rsreehari18/traceglass#traceglass) · [Check 500 interval cases](https://github.com/rsreehari18/traceglass/blob/main/test_traceglass.py)

### More experiments

[Route Lab](https://github.com/rsreehari18/route-lab) · Compare distance and cost on an interactive map  
[RowDelta](https://github.com/rsreehari18/rowdelta) · Track changes across reordered CSV exports  
[AgriSync](https://github.com/rsreehari18/agrisync-demo) · Explore reconciliation with synthetic data
