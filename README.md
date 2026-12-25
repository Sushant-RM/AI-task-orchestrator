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

### Prerequisites

- Node.js 18+
- Redis

### Installation

```bash
# Clone the repository
git clone https://github.com/Sushant-RM/AI-task-orchestrator.git
cd AI-task-orchestrator

# Install dependencies
npm install

# Start Redis
docker run -d -p 6379:6379 redis:alpine

# Run the orchestrator
npm start
```

## Project Structure

```text
AI-task-orchestrator/
├── src/
│   ├── worker.js
│   ├── queue.js
│   └── server.js
├── package.json
└── README.md
```

## License

MIT