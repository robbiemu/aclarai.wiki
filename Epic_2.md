## **Epic: Foundational Refactoring for System Maintainability and Extensibility**

### **1. Epic Goal**

To significantly improve the maintainability, security, and extensibility of the aclarai system by refactoring core components. This epic will externalize all hardcoded prompts and database queries, establish a single source of truth for versioning, expand the data import system to support direct integration with external AI chat platforms, and provide granular control over LLM parameters through the UI. The outcome will be a more robust, configurable, and user-friendly system, paving the way for future feature development and community contributions.

### **2. Features & User Stories**

---

#### **Feature: Pluggable Tool System**

*   **Goal:** To refactor the agent tool system to be pluggable, allowing new tools to be added and existing ones to be replaced via configuration, without modifying the `ToolFactory`.

*   **User Stories:**
    *   **As a developer,** I want to add a new custom tool to an agent by simply implementing a defined interface and registering it in the configuration, so that I can extend agent capabilities without modifying the core `ToolFactory`.
    *   **As a power user,** I want to replace the default web search tool with a different provider (e.g., Brave Search instead of Tavily) by changing a single line in my `aclarai.config.yaml`, so I can use my preferred search API without needing to write any code.
    *   **As a system architect,** I want the `ToolFactory` to be decoupled from specific tool implementations, so that the system is more modular and easier to maintain as new tools are added over time.

---

#### **Feature: Externalized Database Queries**

*   **Goal:** To implement a query loading system that externalizes all hardcoded SQL and Cypher queries into YAML files.

*   **User Stories:**
    *   **As a developer,** I want all database queries to be located in a central `queries/` directory, so I can find and debug them efficiently without searching through the entire codebase.
    *   **As a database administrator,** I want to optimize a specific Cypher query for performance by editing a YAML file in the `settings/` directory, so I can tune the system for my data scale without waiting for a new software release.
    *   **As a security engineer,** I want to audit all database interactions by reviewing a single set of query files, so I can ensure the system is not vulnerable to injection attacks and adheres to security best practices.

---

#### **Feature: Externalized LLM Prompts**

*   **Goal:** To migrate all remaining hardcoded LLM prompts to the existing externalized prompt system.

*   **User Stories:**
    *   **As a prompt engineer,** I want to refine the instructions for the Claimify decomposition agent by editing the `claimify_decomposition.yaml` file, so I can improve the quality of extracted claims without needing to understand the agent's Python code.
    *   **As a developer,** I want to ensure that all agent behavior is defined by version-controlled prompt templates, so that changes to agent logic are transparent and easy to track in `git`.
    *   **As a user,** I want to customize the "personality" or output style of the Concept Summary Agent by modifying its prompt template in my `settings/` directory, so that the generated knowledge pages match my personal or team's preferred tone.

---

#### **Feature: Granular LLM Parameter Configuration**

*   **Goal:** To enable per-model configuration of key LLM parameters (like `temperature` and `max_tokens`) through the UI and configuration files.

*   **User Stories:**
    *   **As a power user,** I want to set a `temperature` of `0.0` for my Claimify agents to get deterministic, factual outputs, while setting a `temperature` of `0.7` for my Concept Summary agent to allow for more creative and readable prose, all from the configuration panel.
    *   **As a developer,** I want to configure a smaller `max_tokens` limit for simple classification agents and a larger limit for complex generation agents, so I can optimize both performance and cost for each specific task.
    *   **As a system administrator,** I want to define global default parameters for all models but be able to override them for any specific model in my `aclarai.config.yaml`, so I can have both general consistency and fine-grained control.

---

#### **Feature: Single Source of Truth (SSoT) for Project Versioning**

*   **Goal:** To refactor the project's versioning system to use the root `pyproject.toml` as the single, authoritative source.

*   **User Stories:**
    *   **As a release manager,** I want to update the project's version number in exactly one place (`pyproject.toml`), so that I can be confident that all services, packages, and documentation will reflect the new version automatically, eliminating the risk of version drift.
    *   **As a developer,** I want to import a `ACLARAI_VERSION` constant from the shared library to use in my service's startup logs, so I can easily verify which version of the code is running in any environment.
    *   **As a contributor,** I want to see a version badge in the main `README.md` that is always up-to-date with the `main` branch, so I can immediately know the current version of the project without checking the source code.

---

#### **Feature: Documentation**

*   **Goal:** This project excels at technical documentation but lacks user documentation. We need to alleviate that.

*   **User Stories:**
    *   **As a user,** I want to be able to look at the readme and have a good sense of what this project is and is not.
    *   **As a contributor,** I want to be able to look at the readme and see what skills I need and may make use of with this project, by listing the project dependencies.
    *   **As a user,** I need a listing of requirements in the readme.
    *   **As a user,** I want a guide that details usage.
    *   **As a user,** I want a demonstration, such as a video showing its usage, so I can be well motivated to dig in and understand what is involved.
    *   **As a researcher,** I want a podcast style discussion of how and why the agentic flows, vector stores and graph databases that were used.

---

#### **Feature: Advanced Import Connectors**

*   **Goal:** To expand the data ingestion system to support direct imports from popular AI chat platforms.

*   **User Stories:**
    *   **As a user,** I want to import my entire ChatGPT history by uploading the `conversations.json` export file, so that all my past conversations are processed and integrated into my knowledge base in a single step.
    *   **As a user,** I want to import a conversation from Claude by simply pasting its public share link into the UI, so I can quickly capture valuable discussions without manual copy-pasting.
    *   **As a user,** I want to connect aclarai to my self-hosted OpenWebUI instance by providing its URL and credentials, so I can automatically sync my local LLM conversations with my knowledge base.
    *   **As a user,** I want to authorize aclarai to access my Google Drive, so it can automatically find and import my conversations from Google AI Studio, keeping my knowledge base effortlessly up-to-date.

---

### **3. Acceptance Criteria**

The Epic is considered complete when:

1.  The `ToolFactory` is fully pluggable and no longer contains hardcoded logic for specific tool implementations.
2.  All SQL and Cypher queries are loaded from external YAML files via a new `QueryLoader` utility.
3.  All LLM prompts are loaded from external YAML files via the existing `PromptLoader` utility.
4.  The configuration system and UI panel support setting `temperature` and `max_tokens` for each configured LLM, with a global default fallback.
5.  The project version is defined only in the root `pyproject.toml` and is accessible at runtime via a shared utility. The `README.md` badge is automated.
6.  The UI supports importing conversations directly from ChatGPT exports, Claude share links, OpenWebUI instances, and Google AI Studio via Google Drive.
7.  All new and refactored components are covered by unit and integration tests.
8.  All relevant documentation has been updated to reflect these new, externalized systems.