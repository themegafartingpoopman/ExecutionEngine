# ExecutionEngine

A robust framework designed for runtime semantics, sophisticated file manipulation, automated testing, and complex workflow task orchestration. ExecutionEngine serves as an orchestration layer, linking runtime conditions, file system operations, network processes, and scheduled workflows into a cohesive operating system for code execution and dependency management.

## Features

*   **Runtime Semantics:** Core functionality for tracking and defining the meaning and context of executed tasks through systems like `runtime_semantics.js`.
*   **Advanced File Management:** Dedicated tools for parsing (e.g., DXF), updating, and evaluating file metadata (e.g., `file_cap_evaluator.js`).
*   **Workflow Orchestration:** YAML-based workflow definitions (`workflow_build.yaml`) supporting automated task orchestration and scheduling.
*   **Network and Process Control:** Capabilities for spawning external processes (`process_spawn.js`) and resolving URIs, integrated for dependency management.
*   **Automated Testing Suite:** Comprehensive testing utilities covering data extraction, diagnostics, security checks, and task list verification.
*   **CLI Interface:** A command-line interface for operational tasks and command execution flow (`cli.js`).

## Installation

To get started with ExecutionEngine, clone the repository and set up your environment.

```bash
git clone https://github.com/themegafartingpoopman/ExecutionEngine.git
cd ExecutionEngine
# Further setup might require installing dependencies or compiling core modules.
```

## Usage

The ExecutionEngine framework can be utilized to define complex sequences of operations, manage persistent data via file operations, and execute predefined workflows.

1.  **Define Workflows:** Utilize `workflow_build.yaml` to define the overall orchestration structure for task scheduling and workflow synchronization.
2.  **Manage Execution:** Invoke the Command Line Interface (`cli.js`) to initiate execution sequences or specific task dependencies.
3.  **Implement Logic:** Core logic is developed within the runtime system, utilizing components like `core/runtime_semantics.js` to govern how tasks interact and manage state.
4.  **Perform File Operations:** Use modules like `file_management/dxf_parser.js` and `file_management/file_updater.js` to handle dependency files and data persistence related to the executed workflow.

## Architecture Modules

The framework is built upon several interconnected modules focusing on specialized task domains:

*   **Core:** Manages foundational runtime behaviors, core instruction execution logic, and specific utility definitions.
*   **File Management:** Handles all input, parsing, evaluation, and update operations related to external files.
*   **Network/Process:** Provides interfaces for external system interaction, including spawning processes and URI resolution, managing external network communication.
*   **Workflow & Utilities:** Contains the orchestration definitions, configuration parsing (YAML), and timeline hook definitions necessary for advanced sequencing.
*   **Testing:** Dedicated tests ensure the integrity, functionality, and security of all operations.