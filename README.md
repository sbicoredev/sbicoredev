<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg"/>
  <img src="./assets/banner-light.svg" width="100%" alt="Sajid, backend and distributed systems. A request flows through an API, a modular monolith, an outbox, a broker, consumers and a read model, traced with OpenTelemetry."/>
</picture>

<p align="center">
  <a href="mailto:sbicoredev@gmail.com">Email</a> ·
  <a href="https://linkedin.com/in/sbicoredev">LinkedIn</a> ·
  <a href="https://x.com/sbicoredev">X</a> ·
  <a href="https://github.com/sbicoredev.gpg">PGP <code>0xA456C1F9B9218446</code></a>
</p>

## About

I'm a backend-focused full-stack developer working with **.NET Core** and **Node.js**. I design systems that stay **observable**, **resilient** and **scalable** in production, and I add architectural complexity only where it earns its place.

## How I design

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.svg"/>
  <img src="./assets/design-light.svg" width="100%" alt="Requirements, then boundaries, data, failure and operations."/>
</picture>

My default is a **modular monolith** with clear module contracts. A module becomes its own service when scaling, deployment or team ownership calls for it.

## Trade-offs I work with

| Problem | Approach | What it costs |
| :--- | :--- | :--- |
| Writing to the database and broker can half-fail | Transactional outbox | Relay lag, at-least-once delivery |
| Messages arrive more than once | Idempotent consumers | Deduplication storage |
| Reads and writes need different shapes | CQRS with read models | Eventual consistency |
| A dependency is slow or down | Timeouts, backoff with jitter, circuit breaker | Careful tuning |
| Modules drift into each other | DDD boundaries, vertical slices | Ongoing discipline |
| A request crosses async hops | OpenTelemetry context propagation | Telemetry volume and sampling |

## Stack

| | |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=cs,ts,js,py" height="40" alt="C#, TypeScript, JavaScript, Python"/> |
| **Backend** | <img src="https://skillicons.dev/icons?i=dotnet,nodejs,nestjs" height="40" alt=".NET, Node.js, NestJS"/> |
| **Messaging** | <img src="https://skillicons.dev/icons?i=kafka,rabbitmq" height="40" alt="Kafka, RabbitMQ"/> |
| **Data** | <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,dynamodb,supabase" height="40" alt="PostgreSQL, MySQL, MongoDB, Redis, DynamoDB, Supabase"/> |
| **Operations** | <img src="https://skillicons.dev/icons?i=aws,docker,linux,githubactions,prometheus,grafana" height="40" alt="AWS, Docker, Linux, GitHub Actions, Prometheus, Grafana"/> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind" height="40" alt="React, Next.js, Tailwind"/> |

## Activity

<p align="center">
  <img height="165" src="./profile/stats.svg" alt="GitHub stats"/>
  <img height="165" src="./profile/top-langs.svg" alt="Most used languages"/>
</p>

---

<p align="center">
  Ask me about <b>system design, .NET Core and NestJS</b>.<br/>
  Open to roles, freelance work and open source. <a href="mailto:sbicoredev@gmail.com">Say hello</a>.
</p>
