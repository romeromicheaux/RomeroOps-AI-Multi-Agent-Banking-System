# RomeroOps AI | Multi-Agent Banking System

![RomeroOps AI banking project banner](assets/banner.svg)

![AWS Bedrock](https://img.shields.io/badge/AWS%20Bedrock-FF9900?style=for-the-badge) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge) ![Claude](https://img.shields.io/badge/Claude-B66A45?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-A68B00?style=for-the-badge) ![RAG](https://img.shields.io/badge/RAG-7048C8?style=for-the-badge)

| Workflow nodes | AI agents | Fictional banking policies |
| :---: | :---: | :---: |
| **26** | **5** | **6** |

**Author: Romero Micheaux**

An educational banking support prototype using n8n, AWS Bedrock, Anthropic Claude, OpenAI embeddings and JavaScript. The 26-node workflow demonstrates agent delegation, RAG, simulated identity checks and human approval.

## Animated architecture

![Animated banking architecture with simulated data pulses](assets/animated-architecture.svg)

*Illustrative animation, not live telemetry or execution status. Animation support depends on the viewer.*

## Architecture — static technical reference

```mermaid
flowchart TD
 U[Chat input] --> I[Simulated identity provider] --> G[Authentication gate] --> O["AI Agent<br/>Banking Orchestrator"]
 B["LLM · AWS Bedrock<br/>Claude Sonnet 4.6"] -. model .-> O
 O -. delegation .-> A["AI Agent<br/>Account Specialist"]
 O -. delegation .-> T["AI Agent<br/>Transaction Specialist"]
 O -. delegation .-> F["AI Agent<br/>Fraud Specialist"]
 O -. delegation .-> L["AI Agent<br/>Loan Specialist"]
 AM["LLM · Anthropic<br/>Claude Sonnet 5"] -. model .-> A
 TM["LLM · Anthropic<br/>Claude Sonnet 5"] -. model .-> T
 FM["LLM · Anthropic<br/>Claude Sonnet 5"] -. model .-> F
 LM["LLM · Anthropic<br/>Claude Sonnet 5"] -. model .-> L
 A -. RAG retrieval tool .-> R["RAG · Retrieval-Augmented Generation<br/>Banking Policy Retrieval"]
 T -. read-only tool .-> D[Simulated account database]
 M["Manual policy ingestion<br/>Six fictional banking policies"] --> V["RAG · Policy Ingestion<br/>In-memory vector store"]
 V -. shared memory key .-> R
 E["OpenAI Embeddings<br/>Retrieval"] -.-> R
 E2["OpenAI Embeddings<br/>Ingestion"] -.-> V
 O --> C{Matched transfer amount above 2500?}
 C -->|Yes| H[Human approval prompt]
 C -->|No| S[Chat response]
 classDef entry fill:#244779,stroke:#75bfff,color:#fff;
 classDef security fill:#176052,stroke:#5ee0bd,color:#fff;
 classDef orchestrator fill:#a55d17,stroke:#ffb65c,color:#fff;
 classDef specialist fill:#49339a,stroke:#b8a5ff,color:#fff;
 classDef data fill:#174b65,stroke:#75c9ff,color:#fff;
 class U,S entry;
 class I,G,C,H security;
 class O specialist;
 class B orchestrator;
 classDef llm fill:#79482e,stroke:#f4b28d,color:#fff;
 class AM,TM,FM,LM llm;
 classDef agent fill:#17558e,stroke:#75c9ff,color:#fff;
 classDef risk fill:#942e49,stroke:#ff9ab0,color:#fff;
 class A,T,L agent;
 class F risk;
 class D data;
 classDef rag fill:#12616e,stroke:#67e8f9,color:#fff;
 class R,M,V,E,E2 rag;
```

The system contains five AI agents: one lead Banking Orchestrator AI Agent powered by AWS Bedrock Claude and four domain-specific specialist AI agents for accounts, transactions, fraud and loans. The orchestrator is configured with Claude Sonnet 4.6 through AWS Bedrock (`global.anthropic.claude-sonnet-4-6`). Each specialist has its own Anthropic chat model node configured as Claude Sonnet 5 (`claude-sonnet-5`). These are the model identifiers in the exported workflow; runtime availability has not been independently verified. 

### RAG — Retrieval-Augmented Generation

The Account Specialist AI Agent uses a banking policy retrieval tool backed by an in-memory vector store (`banking_policies`). A separate manual ingestion path loads six fictional policies. Dedicated OpenAI embedding nodes support ingestion and retrieval. The export does not explicitly specify an embedding model version. The knowledge base covers ATM limits, transfer limits, overdraft fees, fraud escalation, privacy and human approval requirements.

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
