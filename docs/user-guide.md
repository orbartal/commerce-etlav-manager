[← Back to Main README](../README.md)

# 3. User Guide

## Table of Contents

- [3. User Guide](#3-user-guide)
  - [3.1 Quick Start](#31-quick-start)
  - [3.2 Expected Startup](#32-expected-startup)
  - [3.3 System Operations](#33-system-operations)
  - [3.4 Generate Data](#34-generate-data)
  - [3.5 Structured Queries](#35-structured-queries)
  - [3.6 AI/ML Queries](#36-aiml-queries)
  - [3.7 Combined Queries](#37-combined-queries)
  - [3.8 Website and APIs](#38-website-and-apis)
  - [3.9 Running Tests](#39-running-tests)

## 3.1 Quick Start

The final project should require minimal active setup.

The intended workflow is approximately:

```bash
git clone https://github.com/orbartal/commerce-etlav-manager.git
cd commerce-etlav-manager
python scripts/install.py
```

>  **TODO:** No scripts or Docker Compose configuration exist yet. This section describes plans for future implementation.

The installation script will:

1. Validate prerequisites.
2. Download or clone required CommerceETLAV repositories.
3. Prepare infrastructure configuration.
4. Build application Docker images.
5. Start the Docker Compose environment.
6. Wait for service health checks.
7. Initialize required data.
8. Display public service addresses.

A reviewer should require approximately one minute or less of active interaction.

Downloads and Docker image builds may continue automatically for several minutes.

## 3.2 Expected Startup

Expected final output will be similar to:

```text
CommerceETLAV started successfully.

Website:       http://localhost:<port>
API:           http://localhost:<port>
Superset:      http://localhost:<port>
Grafana:       http://localhost:<port>

System status: HEALTHY
```

## 3.3 System Operations

The Manager will provide simple commands or scripts for:

- Start.
- Stop.
- Restart.
- Health check.
- Reset all data.
- Clean the local environment.
- Maintenance operations.

> **TODO:** Add exact commands after implementation.

## 3.4 Generate Data

The Generator will support deterministic commerce scenarios.

Generated data will include structured commerce activity and free-text customer information.

> **TODO:** Add Generator API and examples.

## 3.5 Structured Queries

Users will be able to query structured analytics such as:

- Revenue.
- Orders.
- Conversion rates (advanced version only).
- Product performance.
- Customer journeys.
- Funnel behavior (advanced version only).
- Returns (advanced version only).
- Sales trends over time.

Example questions include:

- What was today's revenue?
- Which product has the highest conversion rate? (Advanced version only.)
- Which products have rapidly increasing return rates? (Advanced version only.)
- Which products appear in the most orders?

> **TODO:** Add API and SQL examples.

## 3.6 AI/ML Queries

Users will be able to query semantic information such as:

- Common customer complaints.
- Emerging product problems.
- Reasons for returns (advanced version only).
- Changes in customer sentiment or reported issues.

Example questions include:

- What problems are customers describing?
- Why are customers unhappy with Product X?
- What new complaint appeared this week?
- What are the main reasons customers return Product X? (Advanced version only.)

> **TODO:** Add AI/ML API examples.

## 3.7 Combined Queries

Combined analysis connects structured trends with semantic information.

### MVP Example

> Which products have the highest sales volume, and what requirements are customers describing for those products?

The structured analytical system identifies the products with the highest sales volume.

The AI/ML system analyzes related client event comments to identify common customer requirements.

### Advanced Version Example

> Which products have rapidly increasing return rates, and what problems are customers describing for those products?

The structured analytical system identifies the affected products.

The AI/ML system analyzes related free text to identify and summarize customer-reported problems.

This example requires return events, which are outside the MVP scope.

## 3.8 Website and APIs

The Website will provide a simple demonstration interface for:

- Pipeline state.
- Generated commerce data.
- Structured analytics.
- AI/ML insights.
- Combined insights.
- System status.

Planned public API groups include:

- Generator API.
- Presenter API.
- Administration API.
- AI/ML API exposed through the Presenter.

> **TODO:** Add API documentation, screenshots, and UI usage instructions after implementation.


## 3.9 Running Tests

Tests run against an already running and healthy
CommerceETLAV environment.

Tester provides automated black-box E2E testing
through the documented service APIs.

### First Runnable E2E Test

The first runnable E2E test validates event generation,
Kafka streaming, ingestion, and raw event persistence
in MinIO.

Tester uses InfraGate REST APIs to inspect and validate
the events available in Kafka and MinIO.

**First E2E Test Flow**

```text
Prepare Clean Test Environment
      ↓
Generate Deterministic Events
      ↓
Wait for Event Processing
      ↓
Prepare Kafka and MinIO Inspection
      ↓
Validate Kafka Events
      ↓
Validate MinIO Events
      ↓
Validate Ingestor Processing Results
      ↓
Execute Test Teardown
      ↓
Generate Test Report
      ↓
PASS / FAIL
```

The first E2E test does not require structured ETL,
analytical queries, AI/ML processing, Presenter,
or Website.

Detailed test execution, validation requirements,
and API documentation are maintained in the
[Tester repository](https://github.com/orbartal/commerce-etlav-tester).

### Future E2E Tests

As additional capabilities are introduced, E2E tests
will extend their coverage to structured analytics,
AI/ML processing, public APIs, and Website functionality.

**Diagram 3.1 — Future Test Flow**

```text
Reset System
      ↓
Generate Deterministic Data
      ↓
Run Data Pipeline
      ↓
Query Public APIs
      ↓
Validate Structured Results
      ↓
Validate AI/ML Results
      ↓
Validate Website
      ↓
PASS / FAIL
```

The project will eventually support two E2E testing methods:

1. REST API testing using Tester.
2. Website testing using Selenium.

Future versions may introduce tenant-based test isolation
so each test can operate in an isolated data world without
resetting the complete system.