# CoreTelemetry: IoT Telemetry Processing Engine

A Java backend engine that ingests, parses, and analyzes simulated telemetry
from a fleet of connected smart home appliances. Built as a demonstration of
enterprise-grade OOP design, with heavy use of interfaces, abstract classes,
inheritance, and polymorphism.

## Project Status

Early development. The `appliance/` package is complete; the `telemetry/`,
`generator/`, `ingestion/`, `analysis/`, and `reporting/` packages are
scaffolded in the architecture but not yet implemented.

## Architecture Overview

The system is organized into six packages, each with a single responsibility:

- `appliance/` — Device domain models (washers, future dryers, etc.)
- `telemetry/` — Immutable data records emitted by devices
- `generator/` — Mock data stream producers for simulation
- `ingestion/` — Stream handling and buffering (HashMap + PriorityQueue)
- `analysis/` — Anomaly detection engine using pluggable rule strategies
- `reporting/` — Health report generation

## Design Principles

- **Program to interfaces.** The analysis engine operates on `Appliance`
  and `TelemetryRecord` contracts, not concrete types.
- **Composition over inheritance for behavior.** Device types use inheritance
  (a SmartDosingWasher *is a* Washer); anomaly rules use composition via the
  Strategy pattern.
- **Injectable `Clock` throughout.** All time sources are injected rather
  than using `Instant.now()` directly, so tests can use a fixed clock for
  deterministic timestamps.
- **Fail fast at boundaries.** Constructors validate all parameters;
  invalid state is rejected immediately rather than propagating.

## Requirements

- Java 17 or later (uses pattern matching for `instanceof` and
  `String.formatted()`)
- No external runtime dependencies in v1

