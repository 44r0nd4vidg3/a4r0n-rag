# Design Decisions — a4r0n-rag

## Goals

- Grounded answers with verifiable citations
- Secure multi-tenant / multi-agent use
- Minimal latency while preserving precision
- Easy integration into a4r0n-agent

## Key Decisions

### Hybrid Retrieval
**Decision**: Dense embeddings + BM25 + cross-encoder rerank.  
**Why**: Pure dense fails on keyword-critical queries; hybrid + rerank is state-of-the-art for precision.  
**Trade-off**: Extra compute; mitigated by caching and selective rerank.

### Chunk-Level ACLs
**Decision**: Store ACL metadata alongside vectors.  
**Why**: Fine-grained control without re-indexing entire docs.  
**Implementation**: Metadata filter before/after vector search.

### Citation Engine
**Decision**: Post-generation span extraction + verification.  
**Why**: Agents need source traces for trust and further tool use.

### Model Agnosticism
**Decision**: Abstract embedder and LLM behind interfaces.  
**Why**: Swap local models (for air-gap) or frontier models without rewrite.

### Observability First
**Decision**: OpenTelemetry-compatible tracing on every hop.  
**Why**: Security research + debugging agent loops requires full path visibility.

## Future Considerations

- GraphRAG extensions for multi-hop
- Adaptive retrieval (agent decides when to retrieve)
- Differential privacy on embeddings
