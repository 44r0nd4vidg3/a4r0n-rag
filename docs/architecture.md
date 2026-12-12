# Architecture — a4r0n-rag

Secure, agent-oriented RAG pipeline.

## High-Level Flow

```mermaid
graph LR
    subgraph Ingest
        Doc[Documents] --> Parser[Parser & Chunker]
        Parser --> Embed[Embedder]
        Embed --> Vec[Encrypted Vector Store]
        Parser --> Meta[Metadata + ACL Store]
    end

    subgraph Query
        Q[Query] --> Sanitize[Sanitizer]
        Sanitize --> Rewrite[Query Rewriter]
        Rewrite --> Hybrid[Hybrid Search]
        Hybrid --> ACL[ACL Enforcer]
        ACL --> Rerank[Reranker]
        Rerank --> Assemble[Context Assembler]
        Assemble --> LLM[LLM]
        LLM --> Cite[Citation Engine]
        Cite --> Out[Grounded Response]
    end

    Vec --> Hybrid
    Meta --> ACL
```

## Components

| Component | Responsibility | Security Controls |
|-----------|----------------|-------------------|
| Parser & Chunker | Semantic + fixed-size chunking with overlap | Content filtering, PII redaction |
| Embedder | Model-agnostic embedding (local or remote) | API key isolation, rate limits |
| Vector Store | Similarity search | Encryption at rest, access isolation |
| ACL Enforcer | Filter results by principal | Document & chunk-level policies |
| Reranker | Cross-encoder precision | Model integrity checks |
| LLM Generator | Answer synthesis | System prompt hardening, output filtering |
| Citation Engine | Span-level grounding | Hallucination detection hooks |
| Audit Logger | Immutable logs | Tamper-evident storage |

## Data Flow Security

1. All traffic TLS 1.3
2. Secrets in vault / env, never in code
3. Least-privilege service accounts
4. Query sanitization against injection
5. Output validation before return to agent

See `docs/design.md` and `docs/security.md` for deeper rationale.
