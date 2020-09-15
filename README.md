# pipeline-guard

An automation suite for managing build pipelines, security checks, code analysis, and workflow synchronization for complex system deployments.

`pipeline-guard` is a robust set of automation scripts and tools designed to integrate security mandates and analytical processes directly into the CI/CD workflow. It enforces quality gates by performing code reviews, generating Software Bill of Materials (SBOMs), executing build profiles, and synchronizing multi-step deployment sequences across various environments.

## Features

*   **Pipeline Management:** Sequences workflows for complex system deployments, ensuring deterministic execution.
*   **Security & Analysis:** Integrated static and dynamic code analysis, including targeted security checks and Software Bill of Materials (SBOM) generation.
*   **Build Control:** Tools to manage the compilation profile and enforce safe build procedures (e.g., build deauther).
*   **System Validation:** Core guard functionalities for self-testing and process integrity checks.
*   **Service Orchestration:** Scripts for interaction with network services, such as Kubernetes workflows.

## Setup and Installation

This suite is implemented using a set of shell scripts and utilities. Proper setup requires ensuring a standard Unix-like environment is available.

### Prerequisites

*   A working shell environment (Bash is preferred).
*   Dependencies specific to the analysis and core tools defined within the source files.

### Initial Setup

1.  **Environment Configuration:** Run the main setup utility to configure the required environment and install general utilities:
    ```bash
    ./dosr_setup.sh
    # Optionally install development tools
    ./fzf_installer.sh
    ```

2.  **Tool Installation:** Ensure all necessary binary tools and dependencies are installed prior to running the main pipeline tasks defined in `ci.sh`.

3.  **Execution:** The process is typically initiated through the master control script:
    ```bash
    ./ci.sh
    ```

## Workflow Overview

The automation flow is governed by sequences that handle various phases of deployment: analysis, core checks, build processes, security validation, and artifact reading.

1.  **Analysis Phase:** Executes code reviews and detailed technical analysis (e.g., `codex_review_phase1.sh`, `go_analysis.sh`).
2.  **Core Guard Check:** Executes the self-test against system integrity (`guard_selftest.sh`).
3.  **Build & Artifact Phase:** Manages compilation profiles and extracts build artifacts (`compile-profile.sh`, `artifact_reader.sh`).
4.  **Security Mandate:** Generates vulnerability information and full dependency SBOMs (`sbom_generator.sh`, `security_check.sh`).
5.  **Workflow Synchronization:** Executes the specific workflow sequence and manages cross-system synchronization via Kubernetes scripts.

For detailed configuration and troubleshooting, refer to the individual scripts located in the `src/` and `tests/` directories.

***

*Disclaimer and Copyright Notices:*
All external contributions and operational guidelines are covered by the terms of `copyright_notice.txt`.