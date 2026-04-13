# Distributed DB Benchmarking Framework

A load testing framework that doesn't just tell you your system is slow — it tells you *why*.

---

## The Problem

Most load testing tools (JMeter, Gatling) tell you that latency spiked at high concurrency. They don't tell you *where* the bottleneck is. Is it the query? The connection pool? The index? The network? This framework was built to answer that question precisely, using metrics and telemetry to pinpoint the root cause rather than just surface the symptom.

---

## What It Found

Running this framework against a production-like PostgreSQL + Redis setup revealed **HikariCP connection pool exhaustion** as the p99 bottleneck:

| Pool Size | p99 Latency | Throughput |
|-----------|-------------|------------|
| 10 (default) | 380ms | Degraded |
| 20 | 240ms | Moderate |
| 40 (tuned) | 120ms | Optimal |

**Result: 3x latency improvement (380ms → 120ms) after tuning pool size from 10 to 40.**

---

## Architecture
- **Load Generation:** Apache Kafka driving 100K+ concurrent requests
- **API Layer:** Java, Spring Boot
- **Database:** PostgreSQL with various pool configurations
- **Cache:** Redis
- **Metrics:** Prometheus + Grafana for real-time telemetry
- **Infrastructure:** AWS EC2

---

## Key Features

- **100K+ concurrent requests** — simulates real production-scale load
- **Root cause analysis** — metrics pinpoint exactly where the bottleneck lives
- **Connection pool profiling** — tests multiple HikariCP configurations automatically
- **Real-time telemetry** — Prometheus + Grafana dashboards show latency distribution live
- **Reproducible results** — deterministic load patterns via Kafka

---

## Why This Matters

Connection pool exhaustion is one of the most common and least diagnosed performance issues in Java backend systems. When pool size is too small:

- Threads queue waiting for a connection
- p99 latency spikes while p50 looks fine
- The problem is invisible without the right metrics

This framework makes it visible and measurable.

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/sainived21/db-benchmarking-framework.git

# Start infrastructure
docker-compose up -d

# Run benchmark
./mvnw spring-boot:run -Dspring-boot.run.arguments="--pool.size=10"

# View results
open http://localhost:3000  # Grafana dashboard
```

**Prerequisites:** Java 17+, Docker, AWS EC2 (for full scale testing)

---

## Configuration

```yaml
benchmark:
  concurrent-requests: 100000
  pool-sizes: [10, 20, 40, 80]
  duration-seconds: 60
  
kafka:
  bootstrap-servers: localhost:9092
  topic: benchmark-requests
  
hikari:
  maximum-pool-size: ${pool.size:10}
  connection-timeout: 30000
```

---

## Tech Stack

![Java](https://img.shields.io/badge/Java-17%2B-orange?style=flat-square&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=flat-square&logo=springboot)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-Load%20Generation-black?style=flat-square&logo=apachekafka)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Primary%20DB-336791?style=flat-square&logo=postgresql)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=flat-square&logo=prometheus)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square&logo=grafana)
![AWS](https://img.shields.io/badge/AWS-EC2-yellow?style=flat-square&logo=amazonaws)

---

## Results Summary

This framework was adopted by internal teams at Accenture for DB-layer diagnostics under production-scale load. The connection pool findings directly informed infrastructure tuning decisions that reduced p99 latency by 3x.

---

## Author

**Sai Nived Mula** — [LinkedIn](https://linkedin.com/in/sainived21) · [Email](mailto:sainived2721@gmail.com)
