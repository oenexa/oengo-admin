# Architecture Specification: oengo-admin

> **Domain:** Commerce/Admin  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
Central back-office operations console for OENGO marketplace managers, support agents, and dispute resolution teams

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oengo-admin manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oengo_admin). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oengo-admin"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
