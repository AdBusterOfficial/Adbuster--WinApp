## Architecture

AdBuster AI Agent 1.6 is a local Python desktop application organised into functional layers. These layers handle document ingestion, knowledge storage, information retrieval, static code analysis, evidence assessment and research reporting.

The architecture combines existing Agent AI 1.5 resources with additional research and analysis capabilities introduced in version 1.6.

### Functional Architecture

**1. User Interface**

A desktop graphical interface built with Python Tkinter.

It provides access to research queries, document imports, claim checking, research reports, stored knowledge, memory and conversation history.

**2. Document Ingestion Layer**

Handles the import and processing of supported document and data formats, including:

- PDF documents.
- TXT and Markdown files.
- Python source code.
- CSV datasets.
- SQLite databases.
- RST documents.
- Experimental logs.

The application also works with GitHub documentation available through its existing repository retrieval and knowledge mechanisms.

**3. Knowledge Storage Layer**

Uses SQLite for local knowledge storage, imported source records, evidence fragments, Python symbol references, database inspection results and research information.

Agent AI 1.5 and 1.6 share the existing `agent_knowledge_15.db` database.

The existing `agent_memory.db` is validated and used without automatic schema migration. Version 1.6 adds its research-related storage structures to the shared knowledge database.

**4. Retrieval and Search Layer**

Processes research questions and searches indexed knowledge and imported source material.

It retrieves matching evidence fragments and provides source information, including document titles, file paths and available page or line references.

Search results are based on the implemented retrieval and matching mechanisms. They should not be interpreted as guaranteed semantic understanding.

**5. Static Code Analysis Layer**

Uses Python's Abstract Syntax Tree (AST) to examine imported Python source code.

It identifies structural elements such as functions, classes and other symbols, and records their names and source locations.

Python code is analysed statically and is not executed by the Agent.

**6. Evidence Assessment and Claim Checking Layer**

Collects and classifies retrieved material into evidence categories:

- Source code.
- Documentation.
- SQLite database records.
- CSV data.
- Log data.
- Unknown sources.

The claim-checking mechanism compares query terms with retrieved evidence and applies rule-based matching thresholds to assign preliminary statuses, such as:

- CONFIRMED IN CODE.
- PARTIALLY CONFIRMED.
- DOCUMENTATION ONLY.
- NO CONFIRMATION FOUND.

These statuses represent the results of the implemented evidence-matching process. They do not constitute independent semantic validation or proof that a feature works in practice.

**7. Research Reporting Layer**

Organises retrieved evidence, source references, assessment results and identified limitations into research reports.

Reports can be stored locally as part of the Agent's research records.

### Evidence Assessment Approach

The Agent distinguishes between three important types of information:

- **Documentation evidence** — what project documents describe.
- **Code evidence** — what can be identified in the imported source code.
- **Experimental data evidence** — what is present in imported databases, CSV files and logs.

The current synthesis mechanism is deterministic and rule-based. It groups sources, extracts selected evidence fragments and identifies possible thematic relationships using lexical similarity. It does not use an additional language model for this synthesis.

Automatically identified relationships and claim statuses require contextual review.

### Architectural Principle

The Agent is designed to keep retrieved information, technical interpretation and evidence assessment distinguishable.

A statement in documentation does not automatically establish that a feature is implemented in source code.

Likewise, finding a command in source code does not establish that it was executed successfully or that the intended physical action occurred.

The architecture is an evolving part of the Agent AI 1.6 research and development project.
