# AI Task Orchestrator

Distributed job queue for AI/agent workloads — built with Node.js, Express, BullMQ, and Redis.

## Features

- Async task execution with retries + exponential backoff
- Idempotency keys to prevent duplicate processing
- Dead-letter queue for failed tasks
- Multi-worker scaling
- Prometheus + Grafana observability

## Tech Stack

- Node.js
- Express
- BullMQ
- Redis
- Prometheus
- Grafana

## Getting Started

```bash
# Install dependencies
npm install

# Start Redis (required by BullMQ)
docker run -d -p 6379:6379 redis:alpine

# Run the orchestrator
npm start
```

## License

MIT