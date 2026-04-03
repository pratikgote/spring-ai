# Spring AI Investigation Report

This report provides a high-level summary, module deep-dive, and identified improvement areas for the Spring AI project.

---

## 1. High-Level Summary

**Spring AI** is a framework that brings Spring's philosophy of portability and modular design to the AI domain. Its primary goal is to provide a unified API for interacting with various AI models (Chat, Embedding, Image, Audio) and Vector Databases, allowing developers to switch between providers with minimal code changes.

### Key Value Propositions:
*   **Portability:** Use a single API for OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Ollama, and more.
*   **Spring Ecosystem Integration:** Native support for Spring Boot Auto-configuration, Starters, and Observability (via Micrometer).
*   **Modular RAG:** A comprehensive ETL framework for document ingestion and a flexible retrieval-augmented generation (RAG) pipeline.
*   **First-Class Tool Calling:** Simplified registration of Java methods as "Tools" that LLMs can invoke.
*   **Model Context Protocol (MCP):** Early and robust support for the new MCP standard, allowing seamless sharing of tools and resources across different AI applications.

---

## 2. Module Deep Dive

### `spring-ai-model` (The Foundation)
This module contains the core abstractions (`ChatModel`, `EmbeddingModel`, `ImageModel`).
*   **Tool Execution:** Handles the complex handshake between the model and the application when a tool call is requested.
*   **Structured Output:** Provides `StructuredOutputConverter` to map raw LLM string responses into POJOs, Lists, or Maps using schema-guided prompts.

### `spring-ai-client-chat` (The Fluent API)
The `ChatClient` is the primary entry point for developers. It offers a fluent API similar to `WebClient` or `RestClient`.
*   **Request Specification:** Allows configuring prompts, system messages, options, and advisors in a builder-style format.
*   **Advisors:** A powerful interceptor pattern (Around-advice) that allows "plugging in" functionality like Chat Memory, RAG, and Tool Calling logic without cluttering the business code.

### `spring-ai-rag` (Modular RAG)
Instead of a monolithic "RAG Chain," Spring AI uses a modular architecture:
*   **Query Transformers:** Rewrite or compress user queries.
*   **Query Expanders:** Split a single query into multiple (e.g., `MultiQueryExpander`).
*   **Document Retrievers:** Fetch relevant chunks from Vector Stores.
*   **Document Joiners:** Combine results from multiple queries or stores.
*   **Query Augmenters:** Stuff the final prompt with the retrieved context.

### `mcp` (Model Context Protocol)
Spring AI provides both MCP Client and Server implementations. This allows a Spring application to either consume tools from an external MCP server or expose its own services as MCP tools that other AI agents can use.

---

## 3. Comparison with LangChain

| Feature | Spring AI | LangChain (Python/JS) |
| :--- | :--- | :--- |
| **Orchestration** | **Advisors:** Interceptor-based, idiomatic to Spring. | **Chains/LCEL:** Functional composition (Pipes). |
| **Language** | Native Java/Kotlin/Scala (Java 17+). | Primarily Python/TS; Java port is separate. |
| **Configuration** | Spring Boot Starters / YAML. | Environment variables / Manual init. |
| **Agents** | Emerging; relies on recursive Advisors (e.g., `ToolCallAdvisor`). | Highly mature "Agent" abstractions (ReAct, etc.). |
| **Observability** | Native Micrometer / OpenTelemetry. | LangSmith (Proprietary) / LangFuse. |

---

## 4. Issues and Areas for Improvement

Based on the investigation, here are the identified gaps:

### Technical Debt & Consistency
*   **Options Inconsistency:** Different model implementations (OpenAI vs. Mistral vs. Anthropic) have slightly different ways of handling model-specific options.
*   **TODOs:** There are numerous `// TODO` markers in the codebase, particularly in the newer `mcp` and `vector-store` modules.

### Missing Features (vs. LangChain)
*   **Advanced Agent Orchestration:** While `ToolCallAdvisor` handles loops, there isn't a high-level "Agent" class or a "Multi-Agent" coordinator that is easily configurable out-of-the-box.
*   **Reranking Support:** First-class "Reranker" steps are less prominent in the core RAG pipeline.

### Documentation & DX
*   **MCP Examples:** Some MCP documentation pages have "TODO" placeholders for examples.
*   **Scala/Kotlin support:** Documentation is heavily Java-centric.

---

## 5. "Good First Issues" for Contribution

1.  **Fill MCP Documentation Gaps:** Provide examples for the MCP server boot starter.
2.  **Implement Pending TODOs in Vector Stores:** E.g., Add HAMMING distance support to `OracleVectorStore`.
3.  **Enhance Model Options:** Improve API structure for `OpenAiSdkChatOptions`.
4.  **Add Evaluators:** Contribute new strategies to the `Evaluator` API.

---

## 6. Agentic Capabilities and Future Plans

### Agentic Loops (ReAct)
Spring AI does not provide a single `Agent` class but achieves agentic behavior through the **Advisor** pattern, specifically via the `ToolCallAdvisor`.
*   **Recursive Loops:** When an LLM requests a tool call, the `ToolCallAdvisor` executes the tool and recursively calls the LLM with the result.
*   **ReAct Implementation:** You can implement Reason + Act by providing a system prompt for reasoning and using the `ToolCallAdvisor` for the "Act" loop.

### Philosophy: Workflows over Agents
Following Anthropic's "Building Effective Agents" research, Spring AI prioritizes **predictable workflows** (Chains, Parallelization, Routing, Orchestrator-Workers, Evaluator-Optimizer) over fully autonomous agents.

### Future Roadmap
The project documentation identifies several "Future Work" areas:
*   **Pattern Composition:** Easier ways to combine these foundational patterns.
*   **Advanced Agent Memory:** Better context window management for long-running agentic tasks.
*   **MCP Integration:** Using the Model Context Protocol for seamless tool sharing.

---

## 7. Appendix: Google Gemini Quick Start

For a complete code example on how to connect to Google Gemini using API keys, refer to [GEMINI_GETTING_STARTED.md](./GEMINI_GETTING_STARTED.md).
