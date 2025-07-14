# Project History & Epic 1 Planning Archive

This section contains the historical planning and decision-making documents for the initial proof-of-concept development of the aclarai system. This content represents the project's evolution during Epic 1 and provides context for architectural decisions made during the initial development phase.

## Project Overview Documents

- [Technical Overview](Technical-Overview)
- [UX Overview](Ux-Overview)
- [Product Definition](Product-Definition)

## Epic 1 Sprint Plans

- [Epic 1 Overview](Epic_1)
- [Sprint Plan](Sprint-plan)
- [Sprint 1: Set up Github](Sprint-1-Set-up-Github)
- [Sprint 1: Start initial repos](Sprint-1-Start-initial-repos)
- [Sprint 1: Scaffold aclarai frontend](Sprint-1-Scaffold-aclarai-frontend)
- [Sprint 1: Build Docker Compose stack](Sprint-1-Build-Docker-Compose-stack)
- [Sprint 1: Implement env](Sprint-1-Implement-env)
- [Sprint 2: Create Tier 1 Markdown](Sprint-2-Create-Tier-1-Markdown)
- [Sprint 2: Implement default plugin](Sprint-2-Implement-default-plugin)
- [Sprint 2: Embed utterance chunks](Sprint-2-Embed-utterance-chunks)
- [Sprint 3: Create nodes in neo4j](Sprint-3-Create-nodes-in-neo4j)
- [Sprint 3: Create agent and integration for Tier 2](Sprint-3-Create-agent-and-integration-for-Tier-2)
- [Sprint 3: Bootstrap scheduler and vault sync job](Sprint-3-Bootstrap-scheduler-and-vault-sync-job)
- [Sprint 3: Implement core ClaimifAI pipeline](Sprint-3-Implement-core-ClaimifAI-pipeline)
- [Sprint 4: hnswlib](Sprint-4-hnswlib)
- [Sprint 4: Vault file watcher](Sprint-4-Vault-file-watcher)
- [Sprint 4: Create noun phrase extractor](Sprint-4-Create-noun-phrase-extractor)
- [Sprint 4: Block syncing loop](Sprint-4-Block-syncing-loop)
- [Sprint 5: Link claims to concepts](Sprint-5-Link-claims-to-concepts)
- [Sprint 5: Refresh embeddings](Sprint-5-Refresh-embeddings)
- [Sprint 5: Enhance Tier 2 summaries](Sprint-5-Enhance-Tier-2-summaries)
- [Sprint 5: Create Update Tier 3](Sprint-5-Create-Update-Tier-3)
- [Sprint 6: Add configuration controls](Sprint-6-Add-configuration-controls)
- [Sprint 6: Pause automation](Sprint-6-Pause-automation)
- [Sprint 6: Implement aclarais core config](Sprint-6-Implement-aclarais-core-config)
- [Sprint 7: Implement entailment evaluation](Sprint-7-Implement-entailment-evaluation)
- [Sprint 7: Apply evaluation thresholds](Sprint-7-Apply-evaluation-thresholds)
- [Sprint 7: Implement coverage evaluation](Sprint-7-Implement-coverage-evaluation)
- [Sprint 7: Implement decontextualization evaluation](Sprint-7-Implement-decontextualization-evaluation)
- [Sprint 7: Implement Shared Tool Factory](Sprint-7-Implement-Shared-Tool-Factory)
- [Sprint 8: Build Gradio Import panel](Sprint-8-Build-Gradio-Import-panel)
- [Sprint 8: Create plugin manager](Sprint-8-Create-plugin-manager)
- [Sprint 8: Display evaluation scores](Sprint-8-Display-evaluation-scores)
- [Sprint 9: Design config panel UI](Sprint-9-Design-config-panel-UI)
- [Sprint 9: Implement trending topics job](Sprint-9-Implement-trending-topics-job)
- [Sprint 9: Implement concept summary agent](Sprint-9-Implement-concept-summary-agent)
- [Sprint 9: Implement top concepts job](Sprint-9-Implement-top-concepts-job)
- [Sprint 9: Schedule highlight and concept jobs](Sprint-9-Schedule-highlight-and-concept-jobs)
- [Sprint 10: Implement Concept clustering job](Sprint-10-Implement-Concept-clustering-job)
- [Sprint 10: Schedule subject jobs](Sprint-10-Schedule-subject-jobs)
- [Sprint 10: Implement subject summary agent](Sprint-10-Implement-subject-summary-agent)
- [Sprint 10: Design config panel UI for subject summary and concept summary](Sprint-10-Design-config-panel-UI-for-subject-summary-and-concept-summary)
- [Sprint 10: Link concepts to subjects](Sprint-10-Link-concepts-to-subjects)

## Architectural Ideas and Concepts

- [Idea: Creating Tier 1 Documents](Idea-creating-tier1-documents)
- [Idea: Front End UI Scaffolding](Idea-front-end-ui-scaffolding)
- [Idea: Neo4J Interaction](Idea-neo4J-ineteraction)
- [Idea: Embedding in VectorDB](Idea-embedding-in-vectordb)
- [Idea: Logging](Idea-logging)
- [Idea: Sketch How to Use a BERT Model with LlamaIndex](Idea-sketch-how-to-use-a-BERT-model-with-llamaindex)
- [Idea: Default Plugin Task](Idea-default-plugin-task)

## Architectural Documentation (Pre-refactoring)

### System Architecture
- [Architecture Overview](Architecture)
- [Graph Schema](Graph-Schema)

### Design Documents
- [Design: Config Panel](Design-Config-Panel)
- [Design: Import Panel](Design-Import-Panel)
- [Design: Review Panel](Design-Review-Panel)

### Technical Architecture
- [On: Claim Generation](On-Claim-Generation)
- [On: Concepts](On-Concepts)
- [On: Docker External Services Integration Plan](On-Docker-External-Services-Integration-Plan)
- [On: Error Handling and Resilience](On-Error-Handling-And-Resilience)
- [On: Evaluation Agents](On-Evaluation-Agents)
- [On: Filehandle Conflicts](On-Filehandle-Conflicts)
- [On: Graph Vault Synchronization](On-Graph-Vault-Synchronization)
- [On: Linking Claims to Concepts](On-Linking-Claims-To-Concepts)
- [On: LLM Interaction Strategy](On-Llm-Interaction-Strategy)
- [On: Noun Phrase Extraction](On-Noun-Phrase-Extraction)
- [On: Pluggable Formats](On-Pluggable-Formats)
- [On: RAG Workflow](On-Rag-Workflow)
- [On: Refreshing Concept Embeddings](On-Refreshing-Concept-Embeddings)
- [On: Sentence Splitting](On-Sentence-Splitting)
- [On: Vault Layout and Type Inference](On-Vault-Layout-And-Type-Inference)
- [On: Vector Stores](On-Vector-Stores)
- [On: Writing Vault Documents](On-Writing-Vault-Documents)

---

**Note:** This content represents the historical development process and may not reflect the current state of the system. For current documentation, please refer to the main repository's `docs/` directory.
