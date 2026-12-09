
# Two Databases, One Research Assistant — Separating Memory from Knowledge

![Two Databases — Separating Memory from Knowledge](Two_Databases_Separating_Memory.png)

As the development of Agent AI progressed, an important architectural decision emerged: separating the assistant's existing memory from its expanding research knowledge.

Rather than placing everything into a single database, Agent AI 1.5 uses two separate SQLite databases, each with a different purpose.

**Two databases. Two responsibilities. One research environment.**

### 1. agent_memory.db — Existing Memory

The original memory database preserves the assistant's established information and operational context.

It provides continuity between interactions and retains previously collected information, including conversation-related data and imported project documentation.

Its role is to preserve what the assistant has already accumulated.

### 2. agent_knowledge_15.db — Research Knowledge

The second database introduces a dedicated space for expanding the assistant's research knowledge.

It is intended to support structured documentation and the organisation of research material, including:

- Imported TXT documents.
- Evidence and observations.
- Research insights.
- Contradictions and comparisons.
- Analytical findings and reports.

Its purpose is to make accumulated research material available for more structured investigation.

### Why keep them separate?

The distinction is important.

Memory provides continuity. Research knowledge provides room for expansion.

Separating these responsibilities creates a more organised architecture and allows the research database to develop without unnecessarily modifying the assistant's existing memory.

The two databases are designed to complement one another rather than compete or duplicate each other's roles.

### A foundation for further development

For research involving CEPA Logic and AdBuster PRO, this approach offers an opportunity to work with information gathered from different sources while maintaining a distinction between previously retained information and newly accumulated research material.

The broader objective is to develop an assistant that does more than retrieve stored information.

It should help organise evidence, examine relationships, identify contradictions and support further technical investigation.

**Memory preserves continuity. Knowledge supports discovery.**

This is the architectural direction behind Agent AI 1.5.

© 2026 D.P-G. | AdBuster Research Labs, Dublin
