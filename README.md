# RomeroOps AI | Multi-Agent Banking System

**Author: Romero Micheaux**

An educational banking support prototype using n8n, AWS Bedrock, Anthropic Claude, OpenAI embeddings and JavaScript. The 26-node workflow demonstrates agent delegation, RAG, simulated identity checks and human approval.

## Architecture

```mermaid
flowchart TD
 U[Chat input] --> I[Simulated identity provider] --> G[Authentication gate] --> O[Banking orchestrator]
 B[AWS Bedrock Claude] -. model .-> O
 O -. delegation .-> A[Account specialist]
 O -. delegation .-> T[Transaction specialist]
 O -. delegation .-> F[Fraud specialist]
 O -. delegation .-> L[Loan specialist]
 A -. retrieval .-> R[Policy vector store]
 T -. read-only tool .-> D[Simulated account database]
 M[Manual policy ingestion] --> R
 E[OpenAI embeddings] -.-> R
 O --> C{Matched transfer amount above 2500?}
 C -->|Yes| H[Human approval prompt]
 C -->|No| S[Chat response]
```

Each specialist uses an Anthropic chat model. Policy ingestion and retrieval share an in-memory vector store.

## Engineering capabilities

- Multi-agent orchestration and domain-specific routing
- AWS Bedrock and Anthropic integration
- RAG over six fictional banking policies
- JavaScript authentication gate and deny-by-default account tool
- Conditional human-in-the-loop approval
- Prompt-level restrictions against fabricated records and real financial actions

## Getting started

1. Import [banking-workflow.json](banking-workflow.json) into compatible n8n.
2. Configure your own AWS Bedrock, Anthropic and OpenAI credentials and supported models.
3. Run manual policy ingestion before testing retrieval.
4. Use fictional data only.

## Limitations and validation

This is a simulation, not a production banking application. The identity provider supplies a fixed fictional identity, not real authentication. The database tool denies access by default using hard-coded authorization values. The approval branch uses a limited regular expression to identify transfer amounts, not comprehensive authorization. No funds can be moved. The in-memory policy store is not durable. Conversation memory is disabled.

The public export removes credential references and internal instance/webhook identifiers and corrects the Loan Specialist tool description. The sanitized export has been inspected but not independently execution-tested. No production security or compliance claims are made.

Suggested validation cases: account inquiries, suspected fraud, loan questions, policy retrieval, transfer requests above the approval threshold and denied account access.

## Portfolio

[Romero Micheaux — AI Portfolio](https://github.com/romeromicheaux/AI-Portfolio)
