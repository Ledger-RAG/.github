# Ledger RAG

**Evidence-first financial-disclosure intelligence, reusable across chat and voice.**

Financial assistants often confuse reporting periods, misread tables, fabricate
citations and leak documents across customers. Ledger keeps retrieval permissions,
evidence provenance, bounded reasoning and evaluation as separate, testable parts
instead of hiding them inside an unconstrained agent.

## Repositories

| Repository | What it holds |
|---|---|
| [ledger-rag](https://github.com/Ledger-RAG/ledger-rag) | The backend, research workspace, ingestion pipeline, phone voice service, compute plane and evaluation suites |

## Highlights

- Permission-aware retrieval: tenant and group ACLs derived on the server from validated OIDC tokens
- Evidence contract: every answer cites its source, disclosure date and exact quote, and abstains when it can't
- Two execution profiles: a low-latency voice path and a tool-using chat path with bounded budgets
- Reproducible evaluation and benchmarks, plus a keyless local demo over fictional disclosures

Start with the [ledger-rag README](https://github.com/Ledger-RAG/ledger-rag#readme).
