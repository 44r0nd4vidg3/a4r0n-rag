# Security Model — a4r0n-rag

## Threat Model

- Prompt injection via user query or retrieved content
- Data exfiltration through malicious documents
- Unauthorized access to sensitive chunks
- Supply-chain attacks on embedding/LLM models
- Audit log tampering

## Controls

| Threat | Mitigation |
|--------|------------|
| Prompt injection | Query sanitizer, system prompt isolation, output schema validation |
| Malicious content | Content scanning on ingest, allow-lists, sandbox for tool-using generators |
| Unauthorized access | Chunk-level ACLs, principal propagation from agent identity |
| Model compromise | Model integrity hashes, local preferred for high-sensitivity |
| Log tampering | Append-only / WORM storage, signed logs |

## Principles

- Least privilege everywhere
- Defense in depth
- Assume breach (audit everything)
- Encryption by default
- No secrets in repo

## Secure Development

- Dependencies pinned + scanned
- Secrets via environment / vault only
- CI security gates (SAST, dependency audit)
