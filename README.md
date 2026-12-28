### Hi, I'm Hongseop Lee

A backend engineer who approaches problems with `data, not intuition`. I started in logistics platforms and then owned the search and display services of a cross-border fashion commerce platform. Product list queries went from 4-5 seconds to 40-50 ms, display search from up to 7 seconds to 20-30 ms, and the indexing pipeline became recoverable instead of quietly losing updates. When something is slow or loses messages, I measure first: traces, queue metrics, and A/B runs before any fix.

Based in Seoul, South Korea. Open to worldwide remote roles and relocation.

---

### Professional achievements

#### Backend Engineer at Mediquitous (Japan Business Backend Team)

_Mediquitous runs NUGU, a Japanese cross-border fashion commerce platform with 1.8M MAU. I owned the search and display (product listing) servers, which handle most of the web and app traffic for product and curation queries._

1. Single `pg_notify` listener replaced with Debezium + Kafka CDC and a Redis buffer, making indexing recoverable with offset-based reprocessing instead of silently losing updates ([write-up](https://medium.com/@hongseop/our-search-index-was-losing-updates-quietly-60e75e1f5813))
2. Product list query from 4-5 s to 40-50 ms (p95/p99) by redesigning the read model on OpenSearch: multilingual subfields, tiered scoring, nested documents
3. Display server search response from up to 7 s to 20-30 ms by replacing wildcard queries with morphological mapping and per-type queries
4. Display APIs redesigned by purpose: list first-page load from up to 12,000 ms to 300 ms
5. Legacy search stack (Go, Python, Elasticsearch) unified into Kotlin and OpenSearch, saving KRW 7-8M (about USD 5.5K) per year
6. Change-event buffer throughput from 12K to 60K per minute, with a 4.3M entry backlog cleared
7. Queue contention cleared: peak product index buffer backlog from 11,980 to 0, and data node CPU peak from 74.2% to 37.7%
8. Kafka consumption throughput 2.3x with a batch listener
9. Bottlenecks located with Tempo distributed tracing: RDS segment latency from 200-300 ms down to 40-60 ms
10. Shared AI development harness for the team (a Claude Code plugin that standardizes sprint orchestration, code review, and PR conventions)

#### Backend Engineer at Wemeet Mobility (Platform Team)

_Wemeet Mobility runs "Jeju Today", a same-day delivery service on Jeju Island, and ROUTY, a logistics optimization SaaS._

1. Inventory transfer response time from 950 ms to 96 ms (90% faster) with domain events
2. Kakao Mobility API bulk processing: 46% faster on average with 92% fewer queries
3. Node.js to Kotlin + Spring Boot MSA migration, with a DDD based redesign of the order service layer
4. Concurrency integrity with Redis distributed locks (barcode scan inbound and outbound, schedulers on several servers)
5. Kafka delivery-status event system with idempotent real-time notifications (Envelope pattern)

---

### Skills

#### Languages
Kotlin, Java, Go

#### Data, Messaging and Search
PostgreSQL, MySQL, MongoDB, Kafka, Debezium (CDC), Redis, OpenSearch, Elasticsearch

#### Framework and Cloud
Spring Boot, Spring Data JPA, QueryDSL, WebClient, AWS (EC2, RDS, S3, Lambda), Docker, GitHub Actions, Nginx

#### Observability and AI tools
Tempo, CloudWatch, Claude Code, Codex, Gemini CLI

---

### Writing

- [Medium](https://medium.com/@hongseop) (English): search and indexing case studies
  - [Our Search Index Was Losing Updates Quietly](https://medium.com/@hongseop/our-search-index-was-losing-updates-quietly-60e75e1f5813)
- [Tech Blog](https://hongseob.tistory.com) (Korean): notes on Spring, JPA, Kotlin, and troubleshooting from work

---

### Links

- [Email](mailto:hongggg66772291@gmail.com)
- [LinkedIn](https://www.linkedin.com/in/hongseob)
- [Medium](https://medium.com/@hongseop)
