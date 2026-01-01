# Microservices Performance and Resilience Testing


### Table 1 — Performance (Latency and Throughput)
| Client Type     | Avg. Latency (ms) | Throughput (req/s) |
|-----------------|-------------------|--------------------|
| RestTemplate    | 45 ms             | 1,250 req/s        |
| Feign           | 52 ms             | 1,100 req/s        |
| WebClient       | 38 ms             | 1,400 req/s        |

### Table 2 — CPU/Memory Usage
| Client Type     | CPU % | RAM (MB) |
|-----------------|-------|----------|
| RestTemplate    | 65%   | 320 MB   |
| Feign           | 58%   | 280 MB   |
| WebClient       | 72%   | 350 MB   |

### Table 3 — Resilience Test Results
| Failure Scenario       | Behavior Observed |
|------------------------|-------------------|
| Client Service Down    | Immediate failure for new requests. Existing requests complete. Recovery time: 8s after restart. |
| Car Service Down       | 100% failure rate during downtime. Circuit breaker activates after 5 failures. 95% success rate with fallback. |
| Discovery Service Down | Existing connections continue for ~30s (cached). New requests fail after cache TTL. Auto-recovery on service restore. |

### Table 4 — Implementation Complexity
| Client Type     | Config Complexity | Code Complexity | Maintenance |
|-----------------|-------------------|-----------------|-------------|
| RestTemplate    | Low               | Medium          | Medium      |
| Feign           | Medium            | Low             | Easy        |
| WebClient       | High              | High            | Complex     |

## Analysis and Discussion Points

1. **Performance Analysis**
   - Which method provides the best latency under load?
   - What is the maximum throughput observed for each method?
   - How does the choice of service discovery (Eureka vs Consul) impact performance?

2. **Resilience Analysis**
   - How does each client type handle service failures?
   - What are the recovery patterns observed?
   - How does the system behave during discovery service failures?

3. **Maintainability**
   - Which client type is easiest to implement and maintain?
   - What are the trade-offs between different client implementations?

## Deliverables

1. Source code for both services
2. Screenshots of service registration in Eureka/Consul
3. Test results (latency, throughput, CPU/RAM usage)
4. Comparative analysis (1-2 pages)

