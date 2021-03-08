# perspective-shader-suite

A framework for calculating and rendering complex 3D geometry, handling data routes, and organizing visual styles and attributes.

This repository implements a comprehensive suite for managing the core mathematical calculations, rendering pipelines, data organization, and visual properties necessary for complex 3D rendering applications. It serves as the foundation for abstracting the complexity involved in translating geometric definitions into viewable visual outcomes.

## ✨ Features

*   **3D Mathematics and Projection:** Core functionality for perspective calculations, projection transformations, and rendering math.
*   **Visual Attribute Management:** A robust system for organizing visual styles, typography, icons, and pattern properties.
*   **Data Routing and IO:** Mechanisms for handling input/output data flows, API interaction, and structured data building (JSON Schema).
*   **Rendering Abstraction:** Functions to snap and process perspective data, essential for generating visual states.
*   **Testing Infrastructure:** Integrated testing methods designed to validate shader functions, geometry logic, and attribute consistency.
*   **View Model Structure:** Classes and structures dedicated to managing settings, state, and UI views across the application.
*   **System Utilities:** Tools for handling string manipulation, configuration, path operations, and agent pipelines.

## 🚀 Setup

This project is designed to run within a JavaScript/Node.js environment.

### Prerequisites

Ensure you have Node.js installed on your system.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/stevadora-harrison3/perspective-shader-suite.git
    cd perspective-shader-suite
    ```

2.  Install necessary dependencies (specific project package dependencies or runtime modules may be required here, inferred from `src/dependencies.js`):
    ```bash
    npm install
    # Or based on a package manager defined in dependencies.js
    ```

## 🖥 Usage

The framework components primarily reside in the `src/` directory, providing modular access to rendering logic, data handling, and style definitions.

### Core Components

*   **Rendering Logic:** Utilizes modules such as `src/projection_transform.js` and `src/shader_demo.js` to define how 3D coordinates are projected and applied to visual properties.
*   **Data Management:** Relies on modules like `src/data_io_example.js` and `src/json_schema_builder.js` to facilitate input processing and structured data representation.
*   **UI and Style Management:** Contains systems like `src/settings_view_model.js`, `src/typography_demo.jsx`, and `src/settings_icons.js` for managing complex visual settings for the user.
*   **Validation:** Integration of detailed testing files such as `src/test_validator.js` and component-specific validators for ensuring output accuracy across rendering calculations.