# Agent AI 1.6 — System Architecture

## 1. Overview

Agent AI 1.6 is a local Python desktop research assistant developed to support technical documentation retrieval, source analysis and evidence-based investigation.

The application builds on the existing Agent AI 1.5 foundation while extending its research and document-analysis capabilities.

Its architecture combines several functional layers within a single Python application using a Tkinter graphical interface.

The main architectural objective is to support research across different types of project material while maintaining a distinction between:

- Existing assistant memory.
- Imported research documentation.
- Source code.
- Experimental data.
- Retrieved evidence.
- Analytical interpretation.
- Verification results.

Agent AI 1.6 is a developing research tool. Its analytical results depend on the quality, completeness and relevance of the available sources and retrieval mechanisms.

---

## 2. Application Structure

The application is organised into functional layers rather than independent services or separately deployed modules.

These layers represent different responsibilities within the same Python application.

The main functional areas are:

1. User Interface Layer
2. Document Ingestion Layer
3. Knowledge Storage Layer
4. Retrieval and Search Layer
5. Static Code Analysis Layer
6. Evidence Assessment and Claim Checking Layer
7. Research Reporting Layer

Each layer contributes to the overall research process while using shared application resources and database connections where required.

---

## 3. User Interface Layer

The User Interface Layer provides access to the application's research and document-management functions.

The desktop interface is implemented using Python Tkinter.

Its main functional areas include:

- Research queries.
- Document and source imports.
- Imported document management.
- Evidence retrieval.
- Claim checking and verification.
- Research results and reporting.
- Assistant memory access.

The interface provides a common environment for interacting with the underlying research functions.

Longer-running operations can be handled through background threads to reduce unnecessary interface blocking.

---

## 4. Document Ingestion Layer

The Document Ingestion Layer manages the introduction of external project material into the research environment.

Supported document and data formats include:

- PDF
- TXT
- Markdown
- RST
- Python source files
- CSV
- SQLite databases
- Log files

The ingestion process extracts available content and prepares it for indexing, retrieval or specialised analysis.

### GitHub Documentation

Existing GitHub documentation imported through the Agent AI 1.5 mechanisms remains available through the existing `agent_memory.db` database.

Agent AI 1.6 retains access to this established documentation collection.

### Additional Research Sources

New research imports handled by Agent AI 1.6 are organised through the shared knowledge database.

Depending on the source type, imported material can be processed into document records, evidence fragments, source metadata or specialised inspection records.

### Source Identification

Imported material can be classified according to its apparent role, including:

- README
- ROADMAP
- SPECIFICATION
- SOURCE CODE
- TECHNICAL OVERVIEW
- REPORT
- WORKING DRAFT

Document classification is based on available metadata, paths, titles and content.

These classifications help organise research material but do not independently establish whether a documented feature exists in the implementation.

---

## 5. Knowledge Storage Layer

The application uses two SQLite databases with separate responsibilities.

### `agent_memory.db` — Existing Memory

This database preserves the established Agent AI memory structures.

It contains:

- Assistant memories.
- Conversation history.
- Previously imported GitHub documentation.

The database is validated and used without automatic schema migration.

Its existing structure is preserved to maintain continuity with Agent AI 1.5.

### `agent_knowledge_15.db` — Shared Research Knowledge

This database provides the shared knowledge storage used by Agent AI 1.5 and Agent AI 1.6.

It retains the existing TXT documentation storage and supports additional research structures introduced in Agent AI 1.6.

These structures include:

- `sources` — imported source information and metadata.
- `evidence_chunks` — extracted and indexed evidence fragments.
- `python_symbols` — references to Python code structures identified through static analysis.
- `database_inspections` — records associated with database inspection.
- `verification_reports` — verification-related records.
- `verification_reports_v16` — additional Agent AI 1.6 verification records.
- `import_errors` — records of import-related errors.

The existing `txt_documents` structure from Agent AI 1.5 is also retained.

### Database Separation

The two databases have different responsibilities.

`agent_memory.db` maintains established assistant memory and previously imported GitHub documentation.

`agent_knowledge_15.db` provides the shared research knowledge storage and supports the extended research functions of Agent AI 1.6.

This arrangement allows research capabilities to be extended while preserving the existing memory database and maintaining compatibility with the Agent AI 1.5 knowledge base.

---

## 6. Retrieval and Search Layer

The Retrieval and Search Layer provides access to information stored in the available documentation and research sources.

Its responsibilities include:

- Processing user queries.
- Identifying relevant documents.
- Searching indexed evidence fragments.
- Ranking matching results.
- Retrieving source information.
- Returning available source references and locations.

Search results can include:

- Document titles.
- Source paths.
- Source types.
- Relevant text fragments.
- Page numbers.
- Source line ranges.
- Matching scores.

The retrieval process uses text normalisation, query-term matching and relevance scoring.

Additional ranking rules can prioritise particular source roles when the query indicates a specific research purpose.

For example, roadmap-related questions can prioritise roadmap material, while implementation-related questions can give additional relevance to Python source files.

### Retrieval Limitations

A high matching score does not necessarily mean that a result is semantically correct or sufficient to support a claim.

Search results identify potentially relevant material.

The retrieved content must still be examined in the context of its source type, meaning and available evidence.

---

## 7. Static Code Analysis Layer

The Static Code Analysis Layer provides structural inspection of imported Python source files.

The analysis uses Python's Abstract Syntax Tree (AST) capabilities.

It can identify and organise information about structures such as:

- Classes.
- Functions.
- Methods.
- Imports.
- Definitions.
- Selected source-code relationships.

The extracted information can be stored as Python symbol references and associated evidence fragments.

### Execution Policy

Imported Python source code is analysed statically.

The analysis process does not execute the inspected source code.

AST-based inspection provides structural information about the available implementation but does not establish that a function has been executed or that a particular runtime result has occurred.

The presence of a function, class or command in source code must therefore be distinguished from evidence of actual runtime behaviour.

---

## 8. Evidence Assessment and Claim Checking Layer

The Evidence Assessment and Claim Checking Layer supports the examination of statements against retrieved project material.

It considers different categories of evidence, including:

- Documentation.
- Python source code.
- SQLite database records.
- CSV data.
- Log files.
- Other available sources.

The objective is to distinguish what is described in documentation from what can be identified in source code or observed in available data.

### Evidence Categories

Evidence is classified according to its source type.

**Documentation evidence**

Shows that a feature, behaviour or design concept is described in the available project documentation.

**Source-code evidence**

Shows that a relevant structure, function, method or implementation element can be identified in the inspected source code.

**Database evidence**

Provides information from available database records and inspected structures.

**CSV and log evidence**

Provides recorded observations or events that may support further investigation.

### Verification Statuses

The claim-checking process can produce statuses such as:

- `POTWIERDZONY W KODZIE`
- `CZĘŚCIOWO POTWIERDZONY`
- `WYSTĘPUJE TYLKO W DOKUMENTACJI`
- `NIE ZNALEZIONO POTWIERDZENIA`

These statuses are generated through the application's evidence-matching and classification rules.

They should be interpreted as research-assessment results rather than definitive semantic verification.

### Important Distinctions

The architecture maintains several important distinctions:

- Documentation describing a feature does not prove that the feature is implemented.
- Finding a function in source code does not prove that it has been executed.
- Finding a command in source code does not prove that a physical device received it.
- A recorded command does not independently prove that the intended physical result occurred.
- A missing search result does not necessarily mean that a feature or behaviour does not exist.

Verification quality therefore depends on the available evidence and the ability to establish its relationship to the investigated claim.

---

## 9. Research Reporting Layer

The Research Reporting Layer organises retrieved information and evidence into structured research outputs.

Its responsibilities include:

- Summarising relevant source material.
- Organising evidence by source type.
- Presenting retrieved fragments.
- Showing available source references.
- Reporting claim-assessment results.
- Identifying limitations in the available evidence.

Research reports are intended to make the relationship between a question, its supporting sources and the resulting analysis easier to examine.

### Evidence-Based Reporting

Reports should distinguish between:

1. Information explicitly stated in documentation.
2. Structures identified in source code.
3. Observations available in experimental data.
4. Interpretations derived from the retrieved material.
5. Conclusions that remain unverified.

The reporting process must not present an interpretation as a confirmed implementation fact without sufficient supporting evidence.

---

## 10. Evidence Assessment Approach

Agent AI 1.6 uses a rule-based approach to evidence retrieval, classification and synthesis.

The current synthesis mechanism is deterministic and does not use an additional language model for generating the synthesis.

It organises selected evidence fragments and groups information according to available source roles and matching criteria.

Textual similarity can help identify potentially related material, but similarity alone does not establish a technical dependency, causal relationship or semantic equivalence.

The resulting analysis should therefore be treated as an aid to research rather than an independent proof of correctness.

### Analytical Limitations

The current architecture has several limitations:

- Search relevance depends on query wording and available indexed content.
- Classification rules may not fully capture the meaning of a document.
- Lexical matching can identify related terms without understanding their complete technical context.
- Static code analysis cannot establish runtime behaviour.
- Database records may not provide sufficient context to establish the origin or meaning of an event.
- Automated claim assessment may require manual examination of the original sources.

These limitations are important when interpreting research reports and verification results.

---

## 11. Architectural Principles

The architecture follows several principles intended to preserve the reliability and traceability of technical research.

### Separation of Memory and Research Knowledge

Existing assistant memory is maintained separately from the shared research knowledge database.

### Source Traceability

Retrieved information should retain references to its original document, source path or available location.

### Evidence Before Interpretation

Analytical conclusions should be based on identifiable source material.

### Documentation and Implementation Separation

A documented capability must not automatically be treated as an implemented capability.

### Static Analysis Without Execution

Imported Python source code is inspected structurally without executing the inspected code.

### Distinction Between Commands and Results

The existence of a command or execution request must not be confused with confirmation of its physical or operational result.

### Preservation of Existing Data

The established `agent_memory.db` structure is preserved without automatic schema migration.

The shared `agent_knowledge_15.db` database supports the additional research structures required by Agent AI 1.6.

---

## 12. Development Status

Agent AI 1.6 extends the existing Agent AI 1.5 foundation with additional document ingestion, source analysis, evidence retrieval and claim-assessment capabilities.

The architecture is implemented within a single local Python desktop application.

Its research and verification mechanisms remain subject to testing and refinement.

Further development may improve:

- Retrieval relevance.
- Source classification.
- Evidence selection.
- Claim-assessment accuracy.
- Research synthesis.
- Import feedback and error reporting.
- Traceability between sources and analytical results.

The current system should be understood as an evolving research assistant rather than a fully automated semantic verification platform.
