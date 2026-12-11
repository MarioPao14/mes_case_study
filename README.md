<h1 align="center">The Smart Manufacturing Hub & Virtual MES</h1>

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-v11.0-E0234E?logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/React-v18.2-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-v5.7-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Prisma-v7.0-2D3748?logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v3.4-38B2AC?logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
</p>

<p align="center">Stop chasing production tasks; let the Virtual Manager run the shop floor.</p>

<br/>

> **Note**: This repository is an architectural case study and system design overview of an internal Manufacturing Execution System (MES) that I designed, built and deployed in production. Proprietary business logic and source code are not included.

<p align="center">
  <img src="docs/images/mes-mockup.jpg" alt="Illustrative mockup of the MES dashboard" width="860" />
  <br/>
  <sub>Illustrative mockup with fictional data. It is a design reconstruction, not a screenshot of the internal system.</sub>
</p>

## At a Glance

| | |
| :-- | :-- |
| **Context** | Wood-products manufacturing plant, Panama |
| **My role** | Ran day-to-day production and designed and built the MES: architecture, backend, frontend, deployment and maintenance |
| **Period** | March 2024 – April 2026 |
| **Stack** | NestJS, React, TypeScript, PostgreSQL, Redis |
| **Result** | Up to 50% higher efficiency (self-reported) and no more manual tracking bottlenecks |

<hr />

## Project Overview

The system is a high-performance **Manufacturing Execution System (MES)** developed to:

- **Orchestrate** production workflows.
- **Balance** operator workloads.
- **Provide** real-time visibility into manufacturing processes.

Built to handle thousands of projects with a high, constant flow of work through the plant, the platform serves as the central hub for operations management, operator day-to-day task execution, and project timeline tracking.

<hr />

## System Capabilities

- **Production Workflow Management**
  End-to-end tracking of items as they traverse different manufacturing stages.

- **Algorithmic Auto-Assignment**
  A smart workload-balancing engine that provisions tasks to operators based on active queues and skill availability.

- **Real-time 'Flightboard'**
  Live dashboard displaying overall production floor status without manual refresh intervals.

- **Logistics-style Timeline Tracking**
  Transparent tracking of project maturation from inception through manufacturing to dispatch.

- **Operational Analytics**
  Productivity tracking, throughput metrics, and operator performance statistics.

- **Touch-friendly Operator Stations**
  Touch-friendly screens where operators work through their assigned tasks on the shop floor.

- **Tool Wear Tracking**
  Tracks tool wear to help keep machinery running.

- **Manager Overrides**
  Manual control so the production manager can override automatic decisions when needed.

- **Sales Estimates and Customer Self-service Portal**
  A sales estimates module and a self-service portal for customers.

<hr />

## Tech Stack

| Domain                | Technology     | Notes                                  |
| :-------------------- | :------------- | :------------------------------------- |
| **Backend**           | NestJS         | Node.js / TypeScript                   |
| **Frontend**          | React.js       | Modular component architecture         |
| **Database**          | PostgreSQL     | Relational Data Modeling               |
| **ORM**               | Prisma         | Typed data access                      |
| **Cache & Event Bus** | Redis          | Fast cache & Pub/Sub engine            |
| **Deployment**        | Render         | Cloud Platform                         |
| **Testing**           | Jest           | Unit & Integration tests               |
| **CI/CD**             | GitHub Actions | Enforcing Semantic Versioning (SemVer) |

<hr />

## Architecture Summary

The application is built on a loosely coupled, highly cohesive modular architecture:

- **Core Foundation:** Uses **NestJS** for the backend to enforce strict boundaries between independent modules.
- **Primary Source of Truth:** Leverages **PostgreSQL**, enforcing rigid data integrity.
- **High-Velocity State Management:** To accommodate scale and concurrent state mutations, **Redis** is layered in for caching and as a broker for event-driven updates. This removes the need for aggressive HTTP polling from frontend clients.

👉 _For highly detailed system components, see [docs/architecture.md](docs/architecture.md)._

<hr />

## Engineering Challenges Solved

1. **Removing Polling Bottlenecks**
   - _Challenge:_ Clients polled for status updates, overwhelming the Node.js event loop due to the high volume of operators.
   - _Solution:_ Re-architected the transport layer to push state changes directly to connected clients via Event-Driven Server-Sent Events (SSE) / WebSockets backed by Redis Pub/Sub.

2. **Database Load Mitigation**
   - _Solution:_ Implemented targeted Redis caching for heavy reads (e.g., the Flightboard aggregates and analytics routines) to drastically reduce PostgreSQL I/O operations.

3. **Concurrency Control**
   - _Solution:_ Implemented robust transactional boundaries and atomic operations within the assignment engine to prevent race conditions when multiple operators attempt to claim or complete tasks simultaneously.

4. **Maintainable Domain Separation**
   - _Solution:_ Using NestJS to enforce strict boundaries between independent domains (e.g., Auth, Telemetry, Scheduler, Assignments) allowed the application to grow without turning into a monolithic "Big Ball of Mud".

<hr />

## Impact and Results

- **Up to 50% higher efficiency** on the production floor after rollout (self-reported).
- **Successfully deployed** and adopted organization-wide for daily operations.
- Achieved **zero perceived latency** for task transitions through the implementation of reactive UI components and event-based backend synchronization.
- Enabled **reliable throughput analytics** that previously required manual consolidation.

<hr />

## Documentation

- [System architecture](docs/architecture.md)
- [Relational data model](docs/data-model.md)
- [Workflows and domain logic](docs/workflows.md)

## Author

**Mario Paolantonio**, Full Stack Developer (Panama). I build operations software for industry and sales, often connected to SAP Business One.

[Portfolio](https://mariopao14.github.io/) · [LinkedIn](https://www.linkedin.com/in/mario1402/) · [GitHub](https://github.com/MarioPao14)
