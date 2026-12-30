![Agent AI 2.0 — Qwen3 1.7B](Agent_AI_2.0.png)

# Agent AI 2.0 — Local AI Research Progress

**Date:** 30 December 2026  
**Project:** Agent AI  
**Development stage:** Research and development  
**Model:** Qwen3 1.7B  
**Runtime:** Ollama — local execution

## 1. A new stage in Agent AI development

Agent AI 2.0 represents a significant development step following the documentation retrieval and synthesis work established in versions 1.8 and 1.9.

The previous development stage introduced local language-model assistance using Qwen 2.5 1.5B.

Version 2.0 moves the project to Qwen3 1.7B, introducing a newer model architecture and a renewed focus on the quality of documentation synthesis.

The objective is not simply to generate text, but to produce coherent, readable and source-supported explanations from accumulated engineering documentation.

## 2. Introducing Qwen3 1.7B

The new configuration uses Qwen3 1.7B, a compact language model from the Qwen3 family, executed locally through Ollama.

The official model specification describes several relevant capabilities:

- Improved instruction following and reasoning capabilities compared with the previous Qwen2.5 generation.
- Support for multilingual text processing.
- A model architecture containing approximately 1.7 billion parameters.
- A documented context length of 32,768 tokens.
- Support for both thinking and non-thinking operation modes.

These are capabilities described by the model developers. Their practical effectiveness within Agent AI is being evaluated through project-specific tests.

**Model reference:** Qwen3 1.7B — local model deployment through Ollama.

## 3. Controlled local AI architecture

Agent AI retains a deliberate separation between document retrieval and language synthesis.

**DOCUMENT COLLECTION → PYTHON RETRIEVAL → RELEVANT FRAGMENTS → QWEN3 SYNTHESIS → OUTPUT VALIDATION → RESULTS**

Each component has a defined responsibility:

**Python retrieval layer**

Searches the indexed documentation, ranks results, selects relevant fragments and maintains their source references.

**Ollama runtime**

Provides the local execution environment for Qwen3 without requiring an external language-model API for synthesis.

**Qwen3 1.7B**

Processes the selected documentation fragments and generates a natural-language synthesis.

**Output validation**

Checks the generated response for source-reference requirements and language-related problems before it is presented as a verified result.

This architecture keeps document access and source selection under the control of the Python application.

## 4. Improving the synthesis process

Development work on version 2.0 has focused on several aspects of generated responses:

- Adjusting generation parameters to reduce incomplete answers.
- Improving instructions for combining information from multiple documents.
- Reducing unnecessary repetition.
- Improving the structure and readability of the synthesis.
- Introducing an additional language-correction stage.
- Preserving source identifiers throughout the generation and correction process.

An important distinction is maintained between a generated response and a verified response.

A response without valid source references must not be presented as a verified documentation result.

## 5. Research tests conducted on 30 December 2026

Three project-related topics were used to evaluate the new configuration.

| Test topic | Observed outcome |
|---|---|
| CEPA Logic | Coherent Polish synthesis with correctly formatted source references. |
| AdBuster 2.0 | Missing source references, repeated content and language errors. |
| CEPA Event Recorder | Unwanted Chinese-language fragments despite the Polish-language requirement. |

The tests demonstrated that Qwen3 can produce useful documentation synthesis, but also exposed inconsistencies in language control, repetition and source-reference generation.

The application correctly identified the AdBuster 2.0 response as unverified when valid citations were missing.

These results represent preliminary application-level research observations, not independent validation of Qwen3 or the underlying technologies.

## 6. What has been achieved

The current development stage has established:

- Integration of Qwen3 1.7B into the Agent AI workflow.
- Continued local model execution through Ollama.
- Preservation of the controlled Python-based retrieval process.
- Multi-document synthesis using selected project documentation.
- An additional language-correction stage.
- Explicit handling of responses that do not meet source-reference requirements.
- Practical testing across different documentation topics.

The most important result is the establishment of a more advanced local AI-assisted synthesis workflow, together with a clearer understanding of its current limitations.

## 7. Next research priorities

The next stage will concentrate on improving reliability rather than expanding the system unnecessarily.

Main priorities:

1. More reliable Polish-language generation.
2. Detection of unwanted language switching.
3. Better prevention of repeated and malformed sentences.
4. Consistent preservation of source references.
5. More reliable correspondence between generated statements and retrieved source material.
6. Regression testing across different project documentation topics.

The existing Qwen3 1.7B configuration and Ollama installation remain the basis for this work.

## 8. Development direction

Agent AI is evolving as a local engineering documentation research assistant.

Its purpose is to make accumulated project knowledge easier to retrieve, connect and understand while retaining traceability to original documents.

The project does not aim to create an autonomous engineering decision-maker. It focuses on controlled retrieval, AI-assisted synthesis and transparent presentation of documentation.

**Agent AI 2.0 — Local AI-assisted documentation search and synthesis.**

**Project:** AdBuster AI Agent  
**Associated Research:** AdBuster PRO / CEPA Logic  
**Author:** D.P-G.  
**Location:** Dublin, Ireland  
**Status:** Private Research & Development
