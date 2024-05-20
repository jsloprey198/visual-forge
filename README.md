# visual-forge

A comprehensive engine for dynamic visual simulation, object creation, state management, and workflow deployment.

Visual Forge serves as an all-in-one framework designed for advanced creative systems, allowing users to define complex states, manage temporal evolution, simulate physics-based animations, and deploy structured workflows visually.

## ✨ Features

- **Dynamic Visual Simulation:** Core engine components facilitate the simulation and dynamic evolution of visual entities using systems like the Game Engine and Bouncing View components.
- **Object Creation & Management:** Robust modules enable the creation, lifecycle tracking, and deletion of objects within the simulated environment.
- **State Management:** Persistent storage mechanisms (`state_config.js`, `agent_history.json`) track the operational state of simulations and workflows.
- **Workflow Deployment:** API endpoints allow for command-based workflow deployment and history management.
- **Core Utilities:** Comprehensive utility files provide advanced features for observable values, asynchronous handling, promise logic, and tracing during execution.
- **Networking:** Integrated networking modules allow for communication, such as onboard script execution and network server deployment.
- **Testing & Verification:** Built-in extensive testing suite ensures the stability and correctness of core functionalities and integrations.

## 🚀 Getting Started

Due to the nature of Visual Forge as a comprehensive engine, specific setup instructions detailed by the core system deployment process must be followed. This project is built around JavaScript/Node.js modules.

### Prerequisites

- Node.js environment

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/jsloprey198/visual-forge.git
   cd visual-forge
   ```
2. Run the bootstrap script to initialize the environment:
   ```bash
   node src/bootstrap.js
   ```

## 📂 Project Structure

- **`src/`**: Contains all the core JavaScript source files, including the main visualization logic, object creation definitions, core engine systems, API endpoints, and utility functions.
- **`src/core/`**: Contains the fundamental algorithms for physics, state management, visual dynamics, and object interactions (e.g., `object_create.js`, `jointanimation.test.js`).
- **`src/api/`**: Defines external communication methods, focusing on workflow deployment and command history operations.
- **`src/network/`**: Implements modules for server operations and onboard visual scripting (`net_server.js`, `onboard_script.mjs`).
- **`src/utils/`**: General utility functions for managing asynchronous operations, observable properties, and history data.
- **`tests/`**: Houses the comprehensive test suite for all modules, ensuring fidelity and correctness across state management, serialization, and core logic.
- **`template.html` / `svg_testcase`**: Templates and specialized test cases utilized within the framework for deployment or validation.

## ⚙️ Usage

Interaction with the Visual Forge engine is primarily done by scripting the core components (`src/main.js`, `src/visual_evolution.js`) to define object states, execute workflows via the API (`src/api/workflow_deploy.js`), and observe the resulting visual simulation.

The system is designed to handle complex relationships between visual, programmatic, and persisted state data, allowing for sophisticated dynamic behavior and deployment.