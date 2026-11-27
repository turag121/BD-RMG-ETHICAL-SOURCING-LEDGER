# Blockchain-Based Ethical Sourcing Ledger (ESL)

A proposed blockchain-based architecture for improving transparency, traceability, and ethical sourcing verification in Bangladesh's Ready-Made Garment (RMG) supply chain.

## Overview

The Ethical Sourcing Ledger (ESL) introduces a shared verification platform that enables suppliers, factories, auditors, buyers, and administrators to track sourcing activities and verify compliance records.

The architecture incorporates a **Dynamic Ethical Trust Score (DETS)** to evaluate factory performance based on labour compliance, workplace safety, environmental performance, audit history, certificate validity, and transparency.

## Key Features

- **Blockchain-Based Verification:** Uses Hyperledger Fabric to anchor verified compliance event hashes and metadata.
- **Dynamic Ethical Trust Score (DETS):** Continuously evaluates factory ethical performance using six compliance dimensions.
- **Supply Chain Traceability:** Tracks material batches and shipments from suppliers to factories.
- **Audit & Compliance Management:** Supports certificate verification, violation reporting, and remediation tracking.
- **Document Integrity:** Verifies document authenticity through on-chain and off-chain hash comparison.
- **Multi-Stakeholder Access:** Supports suppliers, factories, auditors, buyers, and administrators.

## System Architecture

The proposed architecture combines three architectural styles:

- **Microservices Architecture:** Separates the platform into independently scalable business services.
- **Event-Driven Architecture:** Uses Event Sourcing to maintain a complete history of compliance-related activities.
- **Blockchain-Based Ledger:** Provides tamper-evident records of verified compliance events.

### Core Services

1. Supplier Service
2. Factory Service
3. Audit & Compliance Service
4. Material Tracking Service
5. Verification & Traceability Service
6. Dynamic Ethical Trust Score (DETS) Engine
7. Blockchain Ledger Service

## Design Patterns

The architecture incorporates five design patterns:

- Adapter Pattern
- Façade Pattern
- Event Sourcing
- Repository Pattern
- API Gateway Pattern

## Technology Stack

- **Backend Architecture:** Node.js, TypeScript
- **Database:** PostgreSQL
- **Blockchain:** Hyperledger Fabric
- **Communication:** REST API, Event Bus
- **Architecture Documentation:** C4 Model, UML Sequence Diagrams, Component Diagrams, Deployment Diagrams

## Quality Attributes

The proposed architecture addresses:

- Scalability
- Integrity and Auditability
- Security and Privacy
- Supply Chain Traceability
- System Interoperability

## Project Scope

This project focuses on architectural design and documentation rather than a fully implemented production system. It includes system requirements, architectural views, design pattern justifications, Architecture Decision Records (ADRs), and quality-attribute trade-off analysis.

## Contributors

- **Tahmid Tamjid Turag** – Overall architectural design, C4 diagrams, deployment view, blockchain integration layer, and ADR-001 to ADR-003.
- **Md. Mahfuj Rahman** – Design patterns, DETS scoring logic, sequence diagrams, quality-attribute analysis, and ADR-004 to ADR-005.

## Academic Project

**Course:** Software Architecture & Design Patterns

**Institution:** American International University–Bangladesh (AIUB)

**Project Type:** Final Project – Architecture Design
