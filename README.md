# Levada

A lightweight Java-native orchestrator for batch workflows and long-running data services.

> [!WARNING]
> Levada is currently experimental at an early stage of development. 
> It is a learning and a passion project, not production-ready software.

## Overview

Levada aims to provide a small, easy-to-deploy control plane for two kinds of data workloads:

- **Flows**: finite batch workflows represented as directed acyclic graphs (DAGs)
- **Services**: continuously running applications such as Kafka Streams or Spark Structured Streaming jobs

Levada will be usable in two modes:

- **Ad-hoc mode** for executing an individual flow from the command line
- **Server mode** for scheduling flows, supervising services and proiding a web interface

## Core concepts

| Concept | Description                       |
| ------- |-----------------------------------|
| Flow | definition of a finite DAG        |
| Flow run | one execution of a flow           |
| Task | finite unit of work within a flow |
| Service | definition of a long-running workload |
| Deployment | running instance of a service |
| Trigger | manual or scheduled flow invocation |
| Executor | component responsible for launching work |

## Project Goals

Levada is intended to be:

- Java-native
- lightweight and easy to deploy
- suitable for local and small self-hosted environments
- usable from both the CLI and as a persistent server
- observable through a web UI
- explicit about the different lifecycles of batch and streaming workloads
- extensible through custom Tasks and Executors
- simple enough to run without a distributed control plane

## Planned Capabilities

### Batch Flows

- Java-defined workflows
- DAG validation and cycle detection
- sequential and parallel Task execution
- manual and scheduled runs
- retries, timeouts, cancellation
- execution history and logs
- recovery after an orchestrator restart
- backfill support

### Streaming Services

- starting and stopping long-running processes
- health monitoring
- restart policies
- startup and shutdown timeouts
- uptime and restart history
- Service logs and status visibility

### Interface

- REST API
- command-line execution
- visual DAG preview
- Flow run history
- Task logs
- Service monitoring dashboard
- start, stop and restart controls for managed Services

### Non-goals

Levada is not intended to:

- process streaming records itself
- replace Kafka Streams, Flink or Spark
- provide a visual ETL engine
- compete immediately with mature platforms such as Airflow, Dagster, Prefect or Kestra
- support distributed scheduling or high availability in its initial versions

The first objective is a reliable single-node orchestrator with a deliberately small feature set.

## Who is Levada for?

Levada is primarily intended for Java data engineers and JVM-based teams that want to 
define and operate data workflows using their existing Java stack/knowledge.

Many popular data orchestrators use Python as their primary workflow-definition language. 
That is a good fit for many data teams, but it can introduce another language, 
runtime and dependency-management ecosystem into organizations
whose applications and infrastructure are predominantly based on Java.

Levada aims to provide:

- type-safe workflow definitions written in Java
- familiar integration with teh JVM and Spring ecosystem
- one Java toolchain for application and orchestration development
- straightforward execution of Java nad JVM-based data workloads
- supervision of long-running applications such as Kafka Streams services

Levada is and always will be Java-first, but its workloads do not have to be written in Java. A Levada Flow task
may execute a shell command, SQL statement, HTTP request, Python program, Spark application or a containerized workflow.

## Why "Levada"?

Levadas are small irrigation channels found throughout the beautiful portuguese island of Madeira.
They transport water across the island through carefully controlled routes and branching networks.

The name reflects Levada's purpose: coordinating batch Flows and keeping continuous data services flowing.

## Technology

Levada currently uses:

- Java 25
- Spring Boot
- Gradle with Kotlin DSL
- JUnit

## Current Status

The initial Spring Boot project has been created. The first development milestone is to model and validate a simple batch flow:

```extract -> transform -> load```

Execution, persistence, scheduling, service supervision and the web UI will be introduced incrementally.

## Roadmap

### Phase 1 - Flow model

- define the Flow, Task and dependency models
- validate Task identifiers and dependencies
- detect self-dependencies and cycles
- represent Flow and Task states
- test a simple three-Task DAG

### Phase 2 - Batch execution

- execute Tasks in dependency order
- support parallel branches
- propagate failures to downstream Tasks
- add retries, timeouts and cancellation
- record execution events and logs

### Phase 3 - Persistent server

- persist definitions and execution history in database
- add manual and cron-based triggers
- recover interrupted runs after restart
- expose a REST API
- provide ad-hoc CLI execution
- package Levada as a JAR and Docker image

### Phase 4 - Web interface

- list registered Flows
- display a visual DAG preview
- trigger Flow runs
- inspect run history and Task logs
- display live execution states

### Phase 5 - Streaming Services

- launch and stop long-running local processes
- monitor process and HTTP health
- configure restart policies and backoff
- capture Service logs
- display uptime and deployment history
- demonstrate supervision using a Kafka Streams application

## Future Plans

Possible capabilities beyond the initial releases include:

- Docker-based Task and Service execution
- asset-aware and event-driven triggers
- visual Flow authoring
- custom Task plugins
- remote workers
- Kubernetes deployment support
- notifications and alerting
- metrics and tracing integrations
- role-based access control
- distributed scheduling

These features are directional ideas rather than commitments. 
The initial focus remains a small, reliable batch orchestrator and streaming supervisor.
