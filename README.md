# Manufacturing Execution System (MES) Architecture Case Study

> **Note**: This repository contains an architectural case study and system design overview for an internal Manufacturing Execution System (MES) designed, built, and deployed in a production environment. Proprietary business logic and source code have been excluded.

## 🏭 Project Overview
The system is a high-performance **Manufacturing Execution System (MES)** developed to orchestrate production workflows, balance operator workloads, and provide real-time visibility into manufacturing processes. Designed to handle tens of thousands of active records, the platform serves as the central hub for operations management, operator day-to-day task execution, and project timeline tracking.

## ✨ System Capabilities
* **Production Workflow Management**: End-to-end tracking of items as they traverse different manufacturing stages.
* **Algorithmic Auto-Assignment**: A smart workload-balancing engine that provisions tasks to operators based on active queues and skill availability.
* **Real-time 'Flightboard'**: Live dashboard displaying overall production floor status without manual refresh intervals.
* **Logistics-style Timeline Tracking**: Transparent tracking of project maturation from inception through manufacturing to dispatch.
* **Operational Analytics**: Productivity tracking, throughput metrics, and operator performance statistics.

## 🛠 Tech Stack
* **Backend**: NestJS (Node.js/TypeScript)
* **Frontend**: React.js with modular component architecture
* **Database**: PostgreSQL (Relational Data Modeling)
* **Cache & Pub/Sub**: Redis
* **Deployment**: Render Cloud Platform
* **Testing**: Jest (Unit & Integration)
* **CI/CD**: GitHub Actions enforcing Semantic Versioning (SemVer)

## 🏗 Architecture Summary
The application is built on a loosely coupled, highly cohesive modular architecture using NestJS for the backend. It leverages **PostgreSQL** as the primary source of truth, enforcing rigid data integrity. To accommodate scale and concurrent state mutations, **Redis** is layered in for high-velocity caching and as a broker for event-driven updates, removing the need for aggressive HTTP polling from the frontend clients. For highly detailed system components, see [docs/architecture.md](docs/architecture.md).

## 🚀 Engineering Challenges Solved
1. **Removing Polling Bottlenecks**: Initially, clients polled for status updates which overwhelmed the Node.js event loop due to the high volume of operators. Re-architected the transport layer to push state changes directly to connected clients via Event-Driven Server-Sent Events (SSE) / WebSockets backed by Redis Pub/Sub.
2. **Database Load Mitigation**: Implemented targeted Redis caching for heavy reads (e.g., the Flightboard aggregates and analytics routines) to drastically reduce PostgreSQL I/O.
3. **Concurrency Control**: Implemented robust transactional boundaries and atomic operations within the assignment engine to prevent race conditions when multiple operators attempt to claim or complete tasks simultaneously.
4. **Maintainable Domain Separation**: Using NestJS to enforce strict boundaries between independent domains (e.g., Auth, Telemetry, Scheduler, Assignments) allowed the application to grow without turning into a monolithic "Big Ball of Mud".

## 📊 Impact and Results
* Successfully deployed and adopted organization-wide for daily operations.
* Achieved **zero perceived latency** for task transitions through the implementation of reactive UI components and event-based backend synchronization.
* Enabled reliable throughput analytics that previously required manual consolidation.
