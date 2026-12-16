+++
title = "URL Rate Limiting Across an Nginx Cluster: From Centralized Polling to Distributed Counting"
date = "2022-08-01"
slug = "nginx-cluster-url-rate-limiting"
translationKey = "nginx-cluster-url-rate-limiting"
description = "Comparing centrally assigned per-node limits with on-demand counting, synchronous decisions, asynchronous quota batches, central call volume, and Redis sharding."
tags = ["Nginx", "Redis", "Rate Limiting"]
draft = false
+++

An Nginx video cluster has 300 edge nodes, and requests for `/1.mp4` may land on any of them. How can we rate-limit this URL across the cluster and accurately control the admitted traffic at **100 QPS, 10,000 QPS, or 100,000 QPS**?

Dividing the cluster's total traffic by its node count gives a theoretical average. Where requests actually land also depends on traffic volume and scheduling.

| Cluster request rate | Theoretical average per node | Possible actual distribution |
| --- | ---: | --- |
| 100 QPS | About 0.33 QPS | Requests may reach only four or five nodes, leaving the others idle. |
| 10,000 QPS | About 33 QPS | Observed per second, a single node's traffic may fluctuate between 0 and 100 QPS. |
| 100,000 QPS | About 333 QPS | If everyday traffic stays at this level and the load balancer distributes it relatively evenly, most nodes will have similar QPS. |

## The old approach: poll centrally every 30 seconds, then assign per-node limits

A central server collects URL QPS from every edge node once every **30 seconds** and assigns per-node limits in proportion to each node's traffic. With 300 edge nodes, every round requires 300 collection requests, followed by aggregation, calculation, and distribution. Slow nodes extend the update time, and a failure of the central server interrupts limit updates for the entire cluster.

### Problem 1: traffic shifts can cause under-enforcement or unnecessary rejection

Suppose one polling round finds that only nodes A and B receive traffic for `/1.mp4`, at **10,000 QPS each, or 20,000 QPS in total**. The business requires the cluster to admit at most **10,000 QPS**, so the central server assigns **5,000 QPS** to each of A and B.

If all client traffic moves to the previously idle node C in the next second, C follows its default allow behavior, potentially admitting all 20,000 QPS. If all traffic moves to A instead, A can admit only 5,000 QPS while B's allocation sits unused. If the shift occurs immediately after limits are distributed, this mismatch can last for nearly a full 30-second polling cycle.

### Problem 2: small cluster quotas are difficult to divide into per-node limits

With a cluster limit of **100 QPS** divided across 300 nodes, each node gets only about `0.33 QPS`. The old implementation's smallest positive per-node limit is `1 QPS`. If every node is assigned `1 QPS` to cover all possible destinations, the effective cluster admission limit depends on how many nodes receive requests.

- If all 300 nodes have enough requests, they can admit `300 × 1 = 300 QPS` in total.
- If requests reach only 10 nodes, they can admit at most `10 × 1 = 10 QPS`, while the allocations on the other 290 nodes remain unused.

## The new approach: edges request quota on demand, and the center accumulates counts per second

When an edge requests quota, it sends the business cluster `cluster`, rate-limit rule `key`, one-second window `ts`, and requested amount `step`. The timestamp is a separate request parameter. The center looks up or creates the counter for that second using **`cluster&key&ts`**, adds `step` while holding a shared-memory lock, and returns the cumulative count.

### Synchronous mode: decide one request at a time, using 100 QPS as an example

First, assume the rate-limiting center is a Redis instance. Each request that needs to consult the center asks for one unit of quota. Redis atomically increments the current second's counter by `1`, and the edge waits for the response before deciding. **A returned value of `100` or less allows the request; a value above `100` rejects it.**

Suppose A and B have already raised the current second's counter to `99`, and traffic then moves to C. C's first request receives `100`, consuming the last slot for that second. The next quota request receives `101`, so its associated business request is rejected. Requests in the next second carry a new `ts`, which selects the new window's counter. Even if requests reach only four or five nodes, those nodes can collectively use all 100 units of quota.

For a few hundred requests per second that require rate-limit decisions, counting each one individually provides a direct decision as long as the round-trip latency to the center is acceptable.

### Asynchronous mode: request quota in batches, using 10,000 QPS as an example

Once the limit rises to **10,000 QPS**, synchronous requests made one at a time produce about 10,000 calls per second to the center if traffic is sufficient to consume the quota. Every business request that consults the center also waits for an additional network round trip. In asynchronous mode, the edge **debits its local balance first, then requests a batch of quota in the background**. Until feedback that the limit has been reached arrives, the edge can admit requests and temporarily let its balance go negative, settling it when the response arrives.

#### How much quota should each batch request?

The edge takes the larger of its request count in the previous second and the number of requests received so far in the current second. By default, it divides that value by `10`, rounds down, and requests at least `1` unit. If the outstanding local deficit is larger, the batch request uses that deficit instead.

Suppose A received 50 requests for `/1.mp4` in the previous second. When the first request of the next second arrives, A estimates its initial batch demand using one tenth of the previous second's traffic: `max(50, 1) / 10 = 5`. A admits the request, debits its local balance to `-1`, and simultaneously requests **5 units of quota** from the center.

If the center grants the full amount, A's balance becomes `-1 + 5 = 4` when the response arrives. The next four requests debit the local balance directly: **five business requests produce only one call to the center**.

If traffic suddenly concentrates on A, the next batch estimate rises to 8 once 80 requests have arrived in the current second. If traffic moves away, A receives no new requests and makes no new quota requests. The previous second's traffic estimates the initial batch size, while actual arrivals in the current second adjust subsequent batches.

#### How is a batch settled when it crosses the limit?

Suppose the cluster limit is `10,000`, the central counter is already at `9,992`, and edge A requests another `10` units. The center returns `10,002`, so only `8` units of that batch fall within the limit.

If A has already admitted `5` requests before the response arrives, its local balance is `-5`. Adding the `8` granted units brings the balance to `3`. A now knows that the cluster's quota for this second is exhausted, but it can still admit three more requests using its remaining balance. Once that balance is consumed, it rejects further requests directly. If several edges admit requests before receiving feedback that the limit has been reached, a brief overshoot can still occur within the current second.

## How many counter-update QPS does one gateway cluster generate at the center?

Consider **300 edge nodes, one URL rule, and the default divisor of 10**. Under stable traffic, estimate each node's calls by dividing its request count by its batch size and rounding up, then add the results across all nodes.

For example, 10,000 QPS spread evenly across 300 nodes can be approximated as 200 nodes receiving 33 requests each and 100 nodes receiving 34 each. If the distribution is similar in consecutive seconds, each batch requests `3` units, producing approximately `200 × 11 + 100 × 12 = 3,400` counter updates per second at the center.

| Business request rate for one rule | Stable, evenly distributed traffic | All nodes idle in the previous second; evenly distributed traffic now |
| --- | ---: | ---: |
| 10,000 QPS | About 3,400 updates/second | About 7,800 updates/second |
| 100,000 QPS | About 3,300 updates/second | About 15,300 updates/second |

During a cold start, the previous second's request count is `0`, so edges begin with small batches. Consider a node that receives 33 requests in the current second. Assuming responses arrive promptly and grant the full amount, it requests quota on requests `1, 2, …, 20, 22, 24, 26, 28, 30, 33`, for **26 calls** in total. If all 300 nodes start together, that is approximately **7,800 calls**. Under stable traffic, higher per-node traffic also produces larger batches, so raising business traffic to 100,000 QPS does not necessarily increase calls to the center proportionally.

These estimates assume evenly distributed traffic, timely responses, and sufficient quota. **Counting by the second window in which edges initiate quota requests**, and assuming no retries and at most one quota request per business request for the same rule, a single rule's call volume to the center cannot exceed its business request volume. If one business request matches multiple rate-limit rules, estimate each rule's calls separately and sum them.

## Multiple business clusters share one set of Redis shards

The video cluster has 300 gateways, the image cluster 100, the small-file cluster 400, and the game cluster 20. Gateways in every business cluster hold the same complete list of Redis shards. They apply consistent hashing to the rate-limit key and submit counter requests to the selected shard.

For example, when the video cluster's 300 gateways receive requests for `/1.mp4`, they all increment the counter on shard B. Requests for `/2.mp4` all increment the counter on shard C. Different rules within the same business cluster can be distributed across different Redis shards.

![Business gateway clusters mapping rate-limit keys to shared Redis shards](/posts/nginx-cluster-url-rate-limiting/diagrams/redis-sharding.en.svg)

Consistent hashing reduces **the range of keys affected when the Redis shard cluster scales out or in**. When a shard is added or removed, only the affected subset of rate-limit keys needs to select a new shard.
