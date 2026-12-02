# CNAD Theory Exam — Ctrl+F Keyword Cheatsheet

ET0745 | Chapters 1–3 + Labs 1–3 | Short exam-ready answers

**How to use:** Search a distinctive word from the question (e.g. `cascade`, `rollback`, `query`, `hardcode`, `branch`, `request ID`). For scenario questions, state the pattern, explain how it works, connect it to the scenario, and mention a trade-off if requested. Priority below is inferred from the practical briefing, not a prediction of the actual two questions.

## 1. Fast lookup — scenario → answer

| Search keywords / scenario | Answer / concept | Why |
|---|---|---|
| split monolith, user service, product service, business function | Decompose by Business Capability / DDD | Independent business responsibilities |
| app.js, routes, god object, refactor | Modularity / Separation of Concerns | Separate routing from server setup; easier maintenance and testing |
| query service, read-heavy, read/write, catalog | CQRS | Separate read and write models for independent scaling |
| query multiple services, combine JSON, dashboard, chatty client | API Aggregator | Combines multiple responses into one client response |
| filter, search, query string, req.query | Query parameters (REST) | Filter results without changing resource identity; not necessarily CQRS |
| single entry point, routing, authentication, rate limiting | API Gateway | Centralizes client-facing cross-cutting concerns |
| service fails, timeout, cascading failure, fail fast | Circuit Breaker | Stops calls to unhealthy service temporarily |
| resource exhaustion, connection pool, batch job | Bulkhead | Isolates resource pools |
| distributed transaction, payment failure, rollback, compensation | Saga | Local transactions with compensating actions |
| central controller, complex workflow | Saga Orchestration | Central coordinator manages steps and compensation |
| no central controller, events, simple workflow | Saga Choreography | Services react to events |
| background task, video upload, fire and forget | Asynchronous Messaging / Pub/Sub | Producer does not wait for consumer |
| immediate response, real-time | Synchronous Communication | Requester waits for response |
| parallel independent calls | Branch Pattern | Reduces combined response time |
| sequential dependent calls | Chained Pattern | Each service enriches the request in sequence |
| audit trail, replay, immutable events | Event Sourcing | Reconstructs state from event history |
| shared DB, schema change, data ownership | Database per Service | Prevents database-level coupling |
| gradual migration, legacy coexistence, no big bang | Strangler Fig | Incrementally replaces monolith |
| legacy SOAP/XML, incompatible schema | Anti-Corruption Layer (ACL) | Translates models and protocols |
| dual write, old/new database, synchronization | Tracer Write | Verifies new DB before switching reads |
| legacy shared DB access, temporary API wrapper | Database View / Data Service Wrapper | Avoids new direct DB dependencies |
| changing IP, dynamic containers | Service Discovery | Locates services without hardcoded IPs |
| sidecar, mTLS, east-west traffic | Service Mesh | Infrastructure manages service-to-service networking |
| trace, request ID, correlation ID, CloudWatch | Distributed Tracing / Observability | Follows one request across services |
| logs, metrics, traces | Three Pillars of Observability | Events, numerical measurements, request paths |
| .env, dotenv, API_SECRET, hardcoded port | Twelve-Factor Config | Separates environment-specific settings from code |
| npm, package.json, dependencies | Twelve-Factor Dependencies | Explicit declaration and isolation |
| Git, version control, multiple deployments | Twelve-Factor Codebase | Track application source in version control |
| health check, uptime, self-healing | Resilience / Liveness | Orchestrator can detect unhealthy processes |
| in-memory array, restart, data loss | Stateless Processes / Backing Services | Persistent state should live outside process |
| branch, bugfix, merge, pull request | Git branching / CI/CD | Isolate changes and enable review |
| repeat request, retry, same result | Idempotency | Repetition has same intended effect |
| blue-green, canary, zero downtime | Independent Deployability / CI/CD | Safer staged releases |

## 2. Practical-linked theory — likely useful first

### Refactoring / Modularity / Separation of Concerns / God Object
Refactoring changes internal code structure without intentionally changing external behavior. Moving routes and data logic out of `app.js` makes code easier to understand, maintain and test. `express.Router()` groups related endpoints and allows middleware to be applied at router level. Teams can modify separate route files, reducing merge conflicts and coordination overhead. Splitting routes alone does not create independently deployed microservices; separate running services are needed.

### Why split User Service and Product Service? / Business Capability / Single Responsibility
Each service owns a distinct business responsibility. This improves cohesion and loose coupling, enables independent development, testing, deployment and scaling, and helps isolate failures. For example, high product traffic can be handled by scaling Product Service without scaling User Service. (Lab 1 Q1; Ch2 p14; Ch3 p5–6.)

### Query service / CQRS vs API Aggregator vs query parameters
- CQRS (Command Query Responsibility Segregation): commands create/update/delete; queries read. Separate models can scale independently; read model may be temporarily stale (eventual consistency).
- API Aggregator: one endpoint calls multiple services and combines their JSON responses; reduces client round trips. It need not have a separate read model.
- Query parameters: `/api/products?category=Home` uses `req.query.category` to filter data. This alone does not establish CQRS.
- If Service 3 receives a supplied query implementation, identify the pattern from its actual behavior, not its name.

### Git branch / master / feature / bugfix / merge
A branch is an independent line of development. Work on fixes/features without changing the stable master branch; test, commit and push, then merge approved changes. `feature/` adds functionality; `bugfix/` fixes defects; `hotfix/` fixes urgent production issues; `release/` prepares a release. Branches make parallel development and review easier. (Lab 3 Q5 context.)

### Pull Request (PR) vs local merge / human layer / code review
A PR enables peer review, discussion, approval and automated checks before merging. Reviewers can identify bugs, security issues and maintainability problems, adding accountability and knowledge sharing. A local merge combines Git history but does not inherently require another person's review. Branch protection can enforce review and checks.

### Environment variables / .env / dotenv / process.env / API_SECRET
Store deployment-specific settings outside source code. Change PORT or credentials in environment configuration without editing application logic. `dotenv` loads local `.env`; `process.env.PORT` reads it. Add `.env` to `.gitignore` to prevent accidental secret commits. In production use environment injection or a secret manager. (Lab 1 Q2; Ch2 factor 3.)

### Port management / EADDRINUSE / localhost / Kubernetes
Services running on the same VM normally need different listening ports (e.g. 3000, 3001, 3002) to avoid address conflicts. Separate Kubernetes pods typically have independent network namespaces/IPs and may use the same container port; containers within one pod share networking. (Lab 2 Q1.)

### Health check / liveness / /health / self-healing
A health endpoint lets orchestration platforms determine whether the application is running. A failed liveness probe can trigger a restart; a readiness probe can prevent routing to an instance that is not ready. The lab's `/health` returns HTTP 200 and status UP, with uptime/timestamp or service name. A simple UP response does not verify every dependency. (Lab 1 pp5, Ch1 p13.)

### Middleware / next() / express.json() / API key
Middleware intercepts a request before route handling, supporting parsing, validation, authentication and logging. `next()` passes control onward; rejecting middleware sends a response instead. `express.json()` parses JSON bodies. Register middleware before the routes it protects. Lab 2 uses `x-api-key` checked against `process.env.API_SECRET` on POST only, returning 403 on failure. Real implementations must also reject missing configured secrets.

### REST API / CRUD / HTTP methods / JSON
REST uses resource-oriented endpoints and HTTP methods; JSON is the lab's request/response format. GET reads, POST creates, PUT updates/replaces, DELETE removes. `req.params.id` is a path parameter, `req.query` contains query parameters, `req.body` contains submitted data, `req.headers` contains headers. Path and query parameters normally arrive as strings.

### PUT vs POST / idempotent / input validation
POST typically creates a new resource; repeated POSTs may create duplicates. PUT sets the state of a known resource and is intended to be idempotent. Validate PUT as well as POST because update requests can introduce invalid data (missing name, wrong price type, negative price). Idempotency refers to the intended effect, not necessarily identical response codes. GET and DELETE are also idempotent by HTTP semantics. (Lab 3 Q2–Q3.)

### HTTP status codes / 200 / 201 / 204 / 400 / 401 / 403 / 404 / 409 / 500
| Code | Meaning / use |
|---|---|
| 200 OK | Successful GET or update |
| 201 Created | POST successfully created resource (Lab 1 Q3) |
| 204 No Content | Successful DELETE; no response body |
| 400 Bad Request | Missing/invalid input; client error, not server failure (Lab 2 Q2) |
| 401 Unauthorized | Authentication required or invalid credentials |
| 403 Forbidden | Request refused; lab uses this for invalid API key |
| 404 Not Found | Resource/route does not exist |
| 409 Conflict | Request conflicts with current state, e.g. duplicate unique ID |
| 500 Internal Server Error | Unexpected server-side failure |

### User ID bug / duplicate ID / parseInt / UUID / array length
Potential bug examples (actual exam bug unknown): `req.params.id` is a string, so strict equality against numeric IDs fails unless converted and validated. `users.length + 1` can reuse an existing ID after deletion; use a monotonic counter or database-generated unique IDs (or UUID when suitable). An array is temporary storage and resets on restart. These are debugging possibilities, not confirmed exam requirements.

### Observability / correlation ID / requestId / X-Request-Id / CloudWatch
Observability is understanding internal system behavior using external telemetry. A correlation ID links logs for a request across multiple services; search the ID in centralized logs to trace the failing component. Lab 3 uses `crypto.randomUUID()`, `req.requestId`, `res.setHeader('X-Request-Id', requestId)` and `next()`. For cross-service tracing, propagate the same incoming ID instead of generating a fresh one at every hop. The lab generates an ID for each incoming request; this is a foundation, not a complete distributed tracing system. (Lab 3 Q4.)

### Three pillars / logs vs metrics vs traces / ELK / CloudWatch
Logs = timestamped events and errors; metrics = numeric measurements such as CPU, latency, request rate and error rate; traces = path of an individual request across services. Send stdout logs to centralized platforms such as ELK (Elasticsearch, Logstash, Kibana) or AWS CloudWatch rather than checking each service manually. (Lab 1 Q4; Ch1 p14; Ch2 p24.)

### Postman / curl / API testing / automated request chaining / variables
Postman and curl simulate clients without a frontend. Check HTTP status, response body and headers; test valid input and failure cases. To pass a login response ID into an order request, store it using a Postman post-response script, e.g. `pm.environment.set('userId', pm.response.json().id);` and reference `{{userId}}` in the next request. Adjust JSON field to actual response and select the environment. (Lab 3 Q6.)

## 3. Chapter 1 — Introduction to Cloud Native Applications & Microservices

### Cloud-native / definition / microservices
Cloud-native is an approach to building and running software designed for dynamic cloud environments using independent, loosely coupled services aligned with business capabilities. Core technologies include containers, service meshes, declarative APIs and immutable infrastructure. Microservices are small autonomous components that communicate over networks (HTTP/REST or gRPC), own their data and can be deployed/scaled independently. (pp3–5.)

### Monolithic vs microservices / comparison / differences
| Aspect | Monolith | Microservices |
|---|---|---|
| Structure | Single tightly coupled deployable unit | Independent business services |
| Runtime | Shared process | Isolated processes |
| Communication | In-process calls | Network APIs/messages |
| Data | Shared centralized DB | Each service owns data |
| Deployment | Redeploy entire application | Deploy individual service |
| Scaling | Scale whole app or larger machine | Scale high-demand service independently |
| Technology | Typically shared stack | Polyglot technology choices |
| Failure | Can affect entire app | Faults can be isolated with appropriate design |

### Seven core principles of cloud-native design (Ch1 pp8–15)
1. Microservices-centric architecture — modular, loosely coupled business services.
2. Containerization and orchestration — portable packages and automated lifecycle management.
3. Stateless processes and elasticity — external state enables horizontal scaling.
4. Automation and DevOps (CI/CD) — automated builds, tests and releases; IaC.
5. Resilience and self-healing — assume failures and recover automatically.
6. Observability — centralized logs, metrics and distributed traces.
7. Twelve-Factor App methodology — practices for portable and scalable applications.

### Benefits / advantages / agility / maintenance / organizational scaling
Faster independent releases; cost-effective granular scaling; better resilience through fault isolation; technological freedom (polyglot); smaller codebases easier to maintain; autonomous teams with fewer coordination bottlenecks. (pp21–22.)

### Challenges / disadvantages / trade-offs / complexity / attack surface
Network latency and transient failures; operational overhead (orchestration and CI/CD); cumulative latency across network hops; distributed data consistency; harder debugging across services; larger attack surface requiring authentication, encryption and network policies. Microservices shift complexity toward infrastructure and operations. (pp23–24.)

### Containers / Docker / Kubernetes / orchestration / immutable infrastructure
Containers package application code, runtime and dependencies for consistent execution. Kubernetes automates scheduling, scaling, health checks, networking, rolling updates and rollbacks. Immutable infrastructure replaces deployed images rather than manually editing them in place, improving repeatability and traceability. (p10.)

### Horizontal vs vertical scaling / elasticity / stateless
Horizontal (scale out/in): add/remove instances. Vertical (scale up/down): change resources of one instance. Elasticity automatically adjusts capacity to demand. External state lets any instance handle a request without losing local session data. (pp11,19.)

### CI/CD / DevOps / Infrastructure as Code (IaC) / Terraform
Continuous Integration: frequently integrate code and automatically build/test it. Continuous Delivery: keep verified code packaged and ready for release. Infrastructure as Code uses declarative configuration (e.g. Terraform) to provision infrastructure consistently. Automation reduces manual errors and speeds releases. (p12.)

### Resilience / self-healing / redundancy / load balancing / rate limiting
Resilience is continued or gracefully degraded operation during failures. Self-healing detects failed instances and restarts/replaces them. Redundancy provides spare capacity; load balancing distributes requests among healthy instances; rate limiting constrains traffic to avoid overload; circuit breakers prevent cascading failures. (p13.)

### Polyglot architecture / technology agnostic
Different services may choose different languages, frameworks and databases suited to their needs, reducing technology lock-in. Polyglot persistence specifically concerns different data stores. (pp9,19,22.)

## 4. Chapter 2 — Twelve-Factor App methodology (all 12 factors)

| Factor | Ctrl+F keywords | Exam answer |
|---|---|---|
| 1. Codebase | Git, repository, one codebase multiple deploys | Track one application codebase in version control and deploy it to multiple environments. Lecture emphasizes independent service codebases. |
| 2. Dependencies | npm, package.json, isolation | Explicitly declare and isolate dependencies; do not assume system-wide packages exist. |
| 3. Config | .env, credentials, PORT, API keys | Store deployment-varying configuration in environment, separate from source code. |
| 4. Backing Services | database, cache, queue, swappable | Treat network resources as attached resources configurable by URL and credentials. Swap without rewriting application logic when compatible. |
| 5. Build, Release, Run | immutable release, rollback | Build executable artifact; release combines build and config with unique identity; run launches it. Separate stages. |
| 6. Processes | stateless, session, persistent data | Execute stateless processes; keep persistent state in backing services. |
| 7. Port Binding | app.listen, HTTP, port | Self-contained application exposes service by binding to a port. |
| 8. Concurrency | process model, scale out, worker | Scale horizontally using independent process types/instances. |
| 9. Disposability | fast startup, graceful shutdown | Start/stop rapidly and gracefully for scaling, deployments and recovery. |
| 10. Dev/Prod Parity | drift, works on my machine | Keep development, testing, staging and production as similar as possible. |
| 11. Logs | stdout, event stream, ELK | Treat logs as event streams written to stdout and collected centrally. |
| 12. Admin Processes | migrations, one-off scripts | Run management tasks as isolated one-off processes in matching environments. |

Source: Chapter 2 pp4–12. The lab uses in-memory arrays for simplicity; they do not meet the production external-state goal. Separate services can also live in a monorepo if independently managed; for the exam follow the supplied repository structure and lecture framing.

## 5. Chapter 2 — Microservices design principles (all 12)

| Principle | Meaning |
|---|---|
| 1. Business capabilities / DDD | Model services by business domain, bounded context and single responsibility. |
| 2. Decentralization & data isolation | Database per service; avoid shared schemas; polyglot persistence. |
| 3. CQRS | Separate command/write and query/read models. |
| 4. Synchronous communication | Direct request and immediate response via HTTP/REST, RPC or gRPC. |
| 5. Asynchronous communication | Events/messages via brokers; no immediate response required. |
| 6. Saga | Local transactions and compensating operations. |
| 7. Saga implementation | Choreography (events) vs orchestration (central controller). |
| 8. Fault tolerance | Isolate failure, circuit breaker, idempotent operations. |
| 9. Service discovery & API gateway | Locate dynamic services; centralize client entry and routing. |
| 10. Service mesh | Infrastructure handles service-to-service networking. |
| 11. Deep observability | Logs, metrics, distributed tracing. |
| 12. Independent deployability & CI/CD | Independent releases through automated pipelines, blue-green and canary. |

### Blue-Green vs Canary deployment / rollout / zero downtime
Blue-green uses two equivalent environments and switches traffic to the new version; rollback can switch traffic back. Canary gradually exposes a new version to a small percentage of users, monitors it, then increases exposure. Both reduce rollout risk. (Ch2 p25.)

## 6. Chapter 3 — Design patterns: definitions, scenarios, benefits, trade-offs

### Design pattern / categories
A design pattern is a reusable structural solution to a recurring design problem, not a fixed copy-paste code block. Five categories in lecture: Decomposition, Integration, Data Management, Observability and Cross-Cutting. Migration strategy is also covered. (p3.)

### Decompose by Business Capability / DDD / Bounded Context / Subdomain
Split by business functions (orders, inventory, payments) rather than technical layers (UI, database). Business capability works well for stable functions; DDD decomposes complex domains by business meaning. Bounded context defines a consistent model, language and rules within a boundary. Core subdomain = differentiator (recommendations); supporting = necessary but not differentiating (internal reporting); generic = commodity (authentication/email). Benefit: autonomy, cohesion and independent scaling. (pp5–7.)

### API Gateway / facade / single entry / throttling / SSL termination
All external requests enter a gateway, which routes to services and handles authentication, rate limiting, TLS termination, validation and transformation. Hides internal topology and simplifies clients. Trade-off: potential single point of failure and extra hop; use redundant high-availability deployment. (p9.)

### API Aggregator / chatty network / dashboard / parallel calls
One client request triggers multiple backend calls, often in parallel, and combines responses into one JSON payload. Useful for a mobile dashboard requiring several data sources; reduces client round trips and latency. Trade-off: aggregator must handle downstream failures and response composition. (p10.)

### Asynchronous Messaging / Publish-Subscribe / Pub/Sub / Kafka / RabbitMQ / SNS / SQS
Producer publishes an event to a broker and continues; subscribers process independently without blocking the producer. Example: video upload triggers encoding and notification. Improves decoupling and scalability; trade-off is delayed results and more complex delivery/failure handling. (p11.)

### Synchronous vs asynchronous communication / REST / event-driven architecture (EDA)
Synchronous waits for a response (real-time lookup, immediate validation); easy to reason about but creates temporal coupling and latency/failure dependencies. Asynchronous uses messages/events without waiting (email, background jobs); improves decoupling but introduces eventual results and message handling complexity. (Ch2 pp17–18; Ch3 p11.)

### Branch vs Chained Microservices / parallel vs sequential
Branch: A calls B and C concurrently, then combines results; suitable when calls are independent. Chained: A calls B, B calls C, and so on; suitable when downstream processing depends on previous results. Long chains compound latency and make failures hard to isolate. This architectural branch pattern is unrelated to Git branches. (p12.)

### Database per Service / decentralized data / shared database / polyglot persistence
Each service privately owns its data; others access it through published APIs. Prevents shared-schema changes from breaking multiple services and allows independent database choice (PostgreSQL for billing, MongoDB for catalog, Redis for cache). Trade-off: cross-service joins and transactions are harder; use appropriate CQRS/Saga patterns. (p15.)

### CQRS / Command Query Responsibility Segregation / command side / query side
Command side handles create, update, delete with integrity and validation. Query side handles reads using an optimized, possibly denormalized/pre-joined read model. Scale read traffic separately from writes; events can synchronize models. Example: many catalog views, few purchases. Trade-off: eventual consistency, synchronization complexity. (Ch2 p16; Ch3 p16.)

### Event Sourcing / immutable / append-only / replay / snapshot / audit trail
Store every state-changing event instead of only the latest state. Replay events (or start from snapshot) to reconstruct state. Example: account opened at 0, deposit 500, withdraw 120 → balance 380. Good for audit/compliance/history. Trade-off: storage and replay complexity; projections may be eventually consistent. Different from CQRS (read/write separation); can be combined. (p17.)

### Saga / distributed transaction / compensating transaction / rollback / 2PC
Split a business transaction into local transactions in each service. On failure, compensate previously successful steps, commonly in reverse order, without holding distributed locks. Example: flight booked, hotel booked, car booking fails → cancel hotel and flight. Trade-off: complex compensation and eventual consistency; compensation is a business action, not necessarily a literal database rollback. (pp18–19.)

### Choreography vs Orchestration / Saga implementation
| Choreography | Orchestration |
|---|---|
| No central controller; events trigger next service | Dedicated orchestrator directs each step and compensation |
| Decentralized, loosely coupled | Clear workflow state and easier monitoring/audit |
| Hard to visualize complicated flows | Central dependency and coordinator complexity |
| Best for simple short workflows | Best for complex business-critical workflows |

### Circuit Breaker / cascading failure / timeout / closed open half-open / fallback
Closed: calls flow and errors are monitored. Open: failure threshold reached; immediately reject calls (fail fast), avoiding repeated timeouts. Half-open: after cooldown, permit limited probes; success closes circuit, failure reopens it. Prevents cascading failures and protects caller resources. Trade-off: requires fallback or graceful degradation and suitable thresholds. (p22.)

### Bulkhead / resource isolation / thread pool / connection pool
Separate resources into limited pools so exhaustion in one cannot consume resources reserved for another. Example: batch reports use a different database connection pool from customer requests; batch overload does not block customer traffic. Trade-off: allocation complexity and potentially unused capacity. Circuit breaker stops calls; bulkhead isolates resources. (p23.)

### Sidecar / Service Mesh / Istio / Linkerd / mutual TLS (mTLS)
Sidecar: helper proxy deployed beside application container (same Kubernetes pod) for network proxying, log forwarding, configuration and health support. Service mesh: infrastructure layer managing service-to-service traffic via proxies, supporting mTLS, retries, circuit breaking, load balancing and telemetry. Benefits: consistent networking policies without business code changes. Trade-off: extra infrastructure and operational complexity. API gateway handles client entry; mesh handles internal service communication. (p24.)

### Service Discovery / dynamic IP / registry / DNS
Automatically locate service instances as containers change IPs or scale. Prevent hardcoded endpoint IPs and enable dynamic communication. (Ch2 p22.)

## 7. Chapter 3 — Migration strategy / monolith to microservices

### Pre-migration assessment / dependencies / distributed monolith / 6 Rs
Identify bounded contexts and business ownership; evaluate each workload with the 6 Rs; group tightly coupled dependencies and plan phased migration. Avoid splitting code while retaining deep coupling and shared data dependencies (distributed monolith).

| 6 R | Meaning |
|---|---|
| Re-host | Lift and shift with minimal change |
| Re-platform | Minor platform optimizations |
| Re-factor / Re-architect | Redesign, e.g. microservices decomposition |
| Re-purchase | Replace with SaaS/product |
| Retire | Decommission unnecessary workload |
| Retain | Keep as-is for now |

### Strangler Fig / incremental migration / transform coexist eliminate / big bang
1. Transform: build a replacement microservice for one capability.
2. Coexist: gateway/proxy routes that capability to new service and remaining requests to monolith.
3. Eliminate: once verified, remove old functionality from monolith; repeat.
Benefit: incremental value, lower risk, reversible transition. Trade-off: temporary duplication and coexistence complexity. Directly extracting services in the exam is decomposition; it is only Strangler Fig if old/new systems coexist with gradual traffic migration. (p28.)

### Anti-Corruption Layer / ACL / legacy adapter / SOAP XML JSON
A facade/adapter translates between modern service models/protocols and legacy ones (REST/JSON to SOAP/XML, modern IDs to legacy codes). Prevents legacy schema and language from contaminating new domain models. Trade-off: extra maintenance and latency. (p29.)

### Database decomposition / Tracer Write / dual write / Data Service Wrapper
Tracer Write: write to old and new DB, continue reading old DB until synchronization verified, switch reads, then disable old writes. Incremental and reversible, but must handle synchronization failures. Data Service Wrapper: expose legacy DB via temporary API instead of direct access, reducing dependencies while tables are refactored. (p30.)

### Netflix case study / Zuul / Hystrix / migration
Lecture example: centralized monolith had poor fault isolation and scaling limitations; Netflix incrementally extracted stateless workloads, customer-facing services, then decentralized data. Zuul demonstrates API Gateway; Hystrix demonstrates Circuit Breaker and fallback (static popular movie list when recommendations fail). Use these as historical lecture examples, not current product claims. (pp31–32.)

## 8. Scenario decision matrix — pattern + trade-off

Based on Chapter 3 p33 (Architect's Decision Matrix), with additional patterns from earlier slides.

| Scenario | Pattern | Trade-off |
|---|---|---|
| Incrementally replace legacy functionality | Strangler Fig | Temporary duplicated infrastructure |
| Many reads, few writes | CQRS | Eventual consistency |
| Multi-service distributed transaction | Saga (orchestrated for complex flows) | Compensation and state management |
| Cascading network failures | Circuit Breaker | Fallback and graceful degradation |
| External client routing | API Gateway | Single point of failure unless HA |
| Isolate legacy model | Anti-Corruption Layer | Adapter maintenance and latency |
| Complete audit trail | Event Sourcing | Storage and replay complexity |
| Client needs combined data | API Aggregator | Downstream failure handling |
| Exhausted resource pools | Bulkhead | Resource allocation overhead |
| Slow background task | Pub/Sub | Delayed completion and message handling |

## 9. All lab theory questions — direct answer bank

### Lab 1 (pp2,4,7,8)
- Q1 Separate projects? Independent responsibilities, deployment, maintenance, scaling and team ownership.
- Q2 Change cloud port without code? Inject PORT environment variable; app reads `process.env.PORT`.
- Q3 Why 201 rather than 200? 201 explicitly indicates a resource was successfully created.
- Q4 Where should logs go? Centralized log aggregation such as ELK or CloudWatch for search, monitoring and troubleshooting.

### Lab 2 (pp3,8)
- Q1 Different ports locally but less important Kubernetes? Same VM listener conflicts; separate pods have separate network namespaces and can reuse container ports.
- Q2 Why 400 rather than 500 for validation? Invalid client input is a client-side error; 500 means unexpected server failure.

### Lab 3 (pp5,7,10,13,17)
- Q1 How does express.Router help Products vs Reviews teams? Separate route modules reduce editing conflicts, isolate logic and allow independent testing/middleware.
- Q2 PUT vs POST? PUT updates/replaces a known resource and is idempotent; POST typically creates a new resource and may create duplicates.
- Q3 Why validate PUT again? An update can introduce invalid/missing values just like creation; validation protects integrity.
- Q4 How does requestId help in CloudWatch? Search the shared ID to correlate logs and identify the service where a request failed (propagate the ID across calls).
- Q5 Why PR instead of CLI merge? Human review, approval, discussion, accountability and automated checks protect the stable branch.
- Q6 Postman login ID to Create Order? Store response ID in environment/collection variable via post-response script, then use `{{userId}}` in the order request.

## 10. Source index and scope

- Chapter 1: Introduction to Cloud Native Applications and Microservices, pp3–25 (definitions, principles, architecture comparison, benefits/challenges; comparison infographic p20).
- Chapter 2: Core Design Principles, pp4–12 (all 12 factors), pp14–26 (all 12 microservice principles).
- Chapter 3: Design Patterns, pp5–25 (patterns), pp27–34 (migration and decision matrix).
- Lab 1: Bootstrapping a Microservice, pp2–8.
- Lab 2: Building REST APIs, Security and Configuration, pp3–11.
- Lab 3: Advanced REST APIs & Observability, pp2–17.

The short answers paraphrase the supplied notes. Practical clarifications (e.g. missing API secret, numeric ID conversion, monorepo nuance, readiness vs liveness, additional HTTP codes and trade-offs) are supplemental implementation knowledge. Exact exam theory questions and Service 3 design are not known.
