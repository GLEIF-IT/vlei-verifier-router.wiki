# 🚀 Why Migrate to `vlei-verifier-router`

## Overview

The `vlei-verifier-router` is designed to **scale** and **distribute** requests across multiple `vlei-verifier` instances, significantly improving performance, reliability, and scalability.

This page summarizes why you should use `vlei-verifier-router` instead of relying on a single `vlei-verifier` instance.

----------

## 🔥 Key Benefits of `vlei-verifier-router`

### ✅ Horizontal Scalability

-   Supports adding/removing `vlei-verifier` instances dynamically.
-   Load balancing ensures optimal resource utilization.

### ✅ Fault Tolerance & High Availability

-   Automatic rerouting in case of node failures.
-   Avoids single points of failure inherent in a standalone verifier instance.

### ✅ Improved Performance for Async Clients

-   Handles higher concurrent requests with minimal latency.
-   Scales effectively in **high-throughput** environments.

----------

## 🆚 Performance Comparison: Router vs Single Verifier

We ran **load testing** on both `vlei-verifier-router` and a single `vlei-verifier` instance using an **Async client** under different concurrency loads.

👉 **Full test results:** [Verifier vs Router performance comparison](https://github.com/GLEIF-IT/vlei-verifier-router/wiki/Verifier-vs-Router-performance-comparison-table)

**Test setup:**

Parameter | Value
-- | --
No. of Users | 500, 10000
Concurrent Requests | 25, 50, 100, 250
Total Requests | 500-10000

----------

### 📈 Throughput Comparison (Requests Per Second)

The `vlei-verifier-router` consistently outperforms a single verifier, delivering **higher throughput**, even as the number of users increases.

![chart](https://github.com/user-attachments/assets/c86dd6e9-9b5f-4e2d-bcf9-425cebcfd8d4)


----------

### ⏱️ Average Response Time Comparison

The router maintains **lower response times** compared to a standalone verifier, particularly under heavy load.

![chart(3)](https://github.com/user-attachments/assets/eff79ac0-36cc-4efe-aa45-4b43fba74751)



----------

### ⏱️ Total Processing Time Comparison

![chart(2)](https://github.com/user-attachments/assets/2e2efe0f-233b-4b89-8697-9106824aed91)


----------

## 🚫 Drawbacks of a Single vlei-verifier Instance

Problem | Impact
-- | --
Single point of failure | Downtime or unavailability if it crashes.
Limited concurrency | Bottlenecks with multiple requests.
Poor scalability | Hard to horizontally scale efficiently.
Increased latency | Longer response times under high load.

## ✅ Recommended Use Cases for `vlei-verifier-router`

-   **Production environments** with medium to high traffic.
-   Any deployment requiring **redundancy** and **failover**.
-   Async clients with **high concurrency** needs.

----------

## 🛠️ Resources

-   📂 [vlei-verifier GitHub Repo](https://github.com/GLEIF-IT/vlei-verifier)
-   📈 [Performance Test Results Table](https://github.com/GLEIF-IT/vlei-verifier-router/wiki/Verifier-vs-Router-performance-comparison-table)

----------

