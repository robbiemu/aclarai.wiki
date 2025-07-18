# 🧭 Sprint Plan for Foundational Refactoring

## 🟢 **Sprint 1: Versioning and Documentation**

**Goal:** To establish a single source of truth for the project's version, create foundational user-facing documentation, and automate the version badge in the `README.md`.

**Tasks:**
*   [] Create a shared utility in `shared/aclarai_shared/utils/version.py` that reads the version from `pyproject.toml`.
    *   The utility must reliably find the project root from any service subdirectory.
    *   It should expose a global constant `ACLARAI_VERSION` for easy import.
*   [] Refactor all service `__init__.py` files to remove the hardcoded `__version__` attributes.
*   [] Update the `pre-commit-config.yaml` to include a new hook that runs a script to update version data for the branch. 
    *   Creates a `version.json` file in the root directory
    *   Updates the README version badge
    *   This script will only run if `pyproject.toml` has been modified.
*   [] Update the root `README.md` 
    *   Include a clear project overview, a list of key technologies used, and system requirements for users.
    *   Update the `README.md` to use a `shields.io` badge that reads its version from the new `version.json` file.
    *   Add a section on setting up and running integration tests.
    *   Create a placeholder in the readme for a video demonstration, to be filled in a future task.
    *   Create a placeholder in the readme for a NotebookLM-style podcast on architecture and ai choices in this project, to be filled in a future task.

*   [] Create a new user guide in `docs/guides/` that details basic setup and usage of the application.

## 🟢 **Sprint 2: Advanced Import Parsers and Google Drive Integration**

**Goal:** To expand the import system's capabilities by implementing dedicated plugins for parsing exports from ChatGPT, Claude, and OpenWebUI, and to add a direct integration with Google Drive for importing Google AI Studio conversations.

**Tasks:**
*   [] Implement a plugin for ChatGPT JSON exports.
    *   The plugin's `can_accept()` method must reliably identify the `conversations.json` file structure.
    *   The `convert()` method must iterate through the conversation `mapping` in the JSON file and yield a separate `MarkdownOutput` for each distinct conversation thread found.
*   [] Implement a plugin for Claude's exported conversation files.
    *   The plugin's `can_accept()` method must reliably identify the `conversations.json` file structure.
    *   The `convert()` method must iterate through the conversation `mapping` in the JSON file and yield a separate `MarkdownOutput` for each distinct conversation thread found.
*   [] Implement a plugin for OpenWebUI's export formats.
    *   Create a single plugin that can handle both the exported `.json` and `.txt` formats.
    *   The plugin's `can_accept()` method should detect either format.
    *   The `convert()` method must contain internal logic to route the input to the correct parser (`.json` or `.txt`) based on its structure.
    *   The `.txt` parser must correctly handle `### SPEAKER` headers and ignore `<details>` blocks containing agent thoughts.
*   [] Implement a plugin for Google AI Studio conversation files.
    *   The plugin's `can_accept()` method must reliably identify the Google AI Studio `.json` format by checking for top-level keys like `runSettings` and `chunkedPrompt`.
    *   The `convert()` method must parse the message history from the `chunkedPrompt.chunks` array, correctly mapping `user` and `model` roles.
    *   Since the format lacks a top-level conversation ID, the plugin must generate a stable `source_id` for the `plugin_metadata` by hashing the file's content.
*   [] Implement a Google Drive connector for Google AI Studio.
    *   This will be the only new import method that is not file-based.
    *   Implement the OAuth2 flow to allow users to securely grant access to their Google Drive.
    *   Use the Google Drive API to find and download conversation files specifically from the "AI Studio" folder.
    *   The fetched content will then be passed to the `ImportOrchestrator` to be parsed by the appropriate plugin.
    *   Create a plugin to handle the exported `.json` format that it generates.
*   [] Update the Gradio Import Panel to support Google Drive.
    *   Add a new "Import from Google Drive" button to the UI.
    *   This button will trigger the Google Drive authentication and file selection flow.
    *   The existing file uploader will continue to be used for all file-based imports (ChatGPT, Claude, OpenWebUI, etc.), as no special UI is needed for them.

## 🟢 **Sprint 3: Externalization of Queries and Prompts**

**Goal:** To complete the externalization of all dynamic content by migrating all prompts and database queries to YAML files.

**Tasks:**
*   [] Implement a `QueryLoader` utility in `shared/aclarai_shared/utils/` for loading SQL and Cypher queries/query templates from YAML files, mirroring the `PromptLoader`'s functionality. It should load from `settings/queries` with fallback to `shared/aclarai_shared/queries`.
    *   Refactor all consumers (ie, data-accessing modules like `neo4j_manager`, scheduler jobs) to use the new `QueryLoader`.
    *   Create the `shared/aclarai_shared/queries/` directory and populate it with YAML files containing all database queries from the codebase.
*   [] Refactor all agents with hardcoded prompts to use the `PromptLoader`.
    *   Create YAML files in `shared/aclarai_shared/prompts/` for all remaining hardcoded prompts (Claimify stages, linking, etc.).

## 🟢 **Sprint 4: Advanced Configuration and Finalization**

**Goal:** To implement pluggable agent tools, add granular LLM parameter controls to the UI, update all documentation, and finalize the epic by incrementing the project version.

**Tasks:**
*   [] Implement a dynamic UI component in the Configuration Panel that allows users to enable or disable specific tools for each agent.
    *   This will involve creating a method on the `ToolFactory` to list all available tools.
    *   The UI will write the user's selections to the `tools.agent_tool_mappings` section of `aclarai.config.yaml`.
*   [] Refactor the LLM initialization logic to parse the `model_params` JSON string and pass the parameters to the LLM constructor.
    *   Update the `aclaraiConfig` and UI to support a generic `model_params` JSON text field for each configurable model, allowing users to specify parameters like `temperature` and `max_tokens`.
*   [] Create a new guide, `docs/guides/customizing_agents_and_tools.md`, explaining the new pluggable tool UI and the `model_params` configuration.
*   [] As the final task, update the `version` in the root `pyproject.toml` to `"0.2.0"`.