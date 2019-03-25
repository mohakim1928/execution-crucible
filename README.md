# execution-crucible

The complete set of scripts and harnesses for rigorous testing, system configuration, workflow validation, and artifact execution.

## Overview

`execution-crucible` is a comprehensive suite designed for executing, validating, and deploying complex software workflows and system configurations. It serves as an environment where meticulous testing (E2E, integration), performance benchmarking, system setup (configuration, certificates), artifact handling, and automated workflow gate management take place.

The repository encompasses tooling across several domains, including custom utility functions, core source scripting, detailed workflow phase logic, extensive testing harnesses, and deployment artifacts.

## Core Functionality

This repository provides a unified execution environment capable of managing the full lifecycle of a task, including:

### System & Environment Setup
*   **System Configuration:** Scripts for automated setting up the runtime environment, including system configuration, keychains, and certificate management.
*   **Command Processing:** Tools to configure and process necessary commands for system setup.
*   **Artifact Interaction:** Utilities for managing and fetching necessary data identifiers (e.g., watermark fetching, crosschecking origins).

### Workflow Execution & Validation
*   **Workflow Logic:** Dedicated scripts for defining, validating, and gating sophisticated multi-stage workflows (e.g., scoring gates, conditional evaluation, injection detection, aggregation).
*   **Artifact & Data Handling:** Scripts for executing artifact processing and coordinating complex workflow phases.
*   **Evaluation Modules:** Custom evaluation scripts for budgets and contextual checks.

### Testing & Benchmarking
*   **Rigorous Testing:** Comprehensive test harnesses for various components, including E2E testing, integration tests, pattern-based CRUD checks, and specialized module testing (e.g., SPDK vhost block tests).
*   **Performance Benchmarking:** Tools designed for reproducing and measuring system performance (`benchmark/benchmark.sh`).
*   **Service Validation:** Checks specific API interactions, webhook validations, and harness executions.

### Core Source Logic
*   **Primary Execution:** Direct script access (`src/run.bash`, core service scripts).
*   **Validation:** Functions for validating library execution and commit messages.

### Deployment
*   **Artifact Publishing:** Scripts dedicated to pushing build artifacts and deploying services (`deployment/atlas_deployment.bash`, `deployment/publish_ppa.sh`).

## Setup Instructions

To establish the execution-crucible environment, follow these steps:

1.  **Prerequisites:** Ensure you have all necessary underlying dependencies required by the Python project definitions (e.g., specified by `pyproject.toml`) installed.
2.  **System Configuration:** Configure the execution environment using the setup scripts found under the `setup/` directory. This typically involves setting up system configurations, managing certificates, and establishing keychain environments.
    ```bash
    ./setup/system_configuration.sh
    ./setup/keychain_setup.sh
    ./setup/certificate_setup.sh
    ```
3.  **Dependency Installation:** Use the standard Python project file to manage environment dependencies:
    ```bash
    # Example installation based on project definition
    pip install -e .
    ```
4.  **Workflow Execution:** Execute specific workflows, testing sequences, or artifacts via the designated scripts within the `workflow/` or `tests/` directories.
    ```bash
    # Example: Running an integration test
    ./tests/integration_test.sh

    # Example: Running a specific workflow phase
    ./workflow/phase_3_scoring_gate.sh
    ```
5.  **Artifact Handling & Benchmarking:** Use the dedicated utility scripts for pre-processing and performance measurement.
    ```bash
    # Example: Fetching watermark data
    ./utils/fetch_watermark.sh

    # Example: Running build performance benchmark
    ./benchmark/benchmark.sh
    ```