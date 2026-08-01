---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-size: 25px;
    color: #0f172a;
  }
  h1 { color: #0f172a; }
  h2 { color: #1e293b; border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
  img { display: block; margin: 0 auto; }
  table { font-size: 21px; }
  strong { color: #7c3aed; }
  section.lead { text-align: center; }
  section.danger h2 { color: #991b1b; border-bottom-color: #fecaca; }
  section.danger strong { color: #dc2626; }
  section.backup { background: #f8fafc; }
  section.backup h2 { color: #64748b; }
---

<!-- _class: lead -->

# RAG

### Three strategies that pay off, and how to secure them

**Badr Aldien Soliman**

---

## Why RAG exists

A model knows what it was trained on. It does not know:

- your codebase, your tickets, your contracts
- anything that happened after training
- which of two contradictory documents is the current one

Two ways to fix that: **retrain the model** (slow, expensive, stale again next month) or **hand it the right pages at question time**.

RAG is the second one. Retrieval-Augmented Generation: _look it up, then answer._

---

## The shape of every RAG system

![w:1080](images/rag-pipeline.svg)

---

## The strategy landscape

![w:1080](images/strategy-map.svg)

---

## Strategy 1 — Re-ranking

![w:1080](images/reranking.svg)

---

## Re-ranking — what it costs you

**You pay for it.** One extra model call per query, over ~50 chunks. Typically tens to a couple hundred milliseconds, plus per-call cost.

**You have two `k`s now.** How many to retrieve (wide — 50, 100) and how many to keep (narrow — 3, 5). Tuning the second one matters more than tuning the embedding model.

**It cannot invent what retrieval missed.** A re-ranker only reorders the shortlist. If the right chunk isn't in the top 50, it never appears. Fix recall first, then precision.

> Skip it if your corpus is small and clean enough that the right answer already lands in the top 3.

Otherwise this is the highest return per hour of work in the whole list.

---

## Strategy 2 — Agentic RAG

![w:1080](images/agentic-rag.svg)

---

## Strategy 3 — Contextual retrieval

![w:1030](images/contextual-retrieval.svg)

---

<!-- _class: lead -->

# Securing RAG

Your knowledge base is now part of your prompt.
That makes it part of your attack surface.

---

<!-- _class: danger -->

## The attack surface

![w:1080](images/attack-surface.svg)

---

<!-- _class: danger -->

## The one everybody underestimates

![w:1050](images/prompt-injection.svg)

---

<!-- _class: danger -->

## And the one that's just plain boring

Prompt injection gets the conference talks. **Broken access control** gets the breaches.

The classic bug: retrieval runs as the _service_, and permissions are checked _after_ the model has already read the chunks — or not at all.

- HR docs answer questions asked by interns
- One tenant's contracts surface in another tenant's summary
- Deleted documents keep answering, because nobody deleted the embeddings

> If a user cannot open the file, the chunk must never be a search candidate.

Filter **before** the similarity search. Post-filtering is a leak with extra steps.

---

## A hardened pipeline

![w:1080](images/secure-rag.svg)

---

## The short checklist

**Ingest** — allow-list sources · strip hidden text · record provenance
**Store** — isolate tenants · encrypt · don't index secrets · delete embeddings when you delete docs
**Retrieve** — enforce the _caller's_ ACLs as a pre-filter · cap `k` · rate-limit
**Generate** — fence retrieved text as data · instructions live only in the system prompt
**Respond** — least-privilege tools · human approval for irreversible actions · strip untrusted URLs and images · scan output for PII
**Always** — log the query _and_ the retrieved chunk IDs

---

<!-- _class: lead -->

## Three things to take away

**1.** Start with re-ranking. It fixes the most common failure — the right chunk exists and ranks eighth — for the least work.

**2.** Retrieved content is untrusted input. The model cannot distinguish your instructions from a document's.

**3.** Defence is per-stage. There is no single control that secures a RAG system.

### Questions?

---

<!-- _class: backup -->

## Backup — Knowledge graphs

![w:900](images/graph-rag.svg)

---

<!-- _class: backup -->

## Backup — the academic taxonomy

![w:900](images/rag-types.svg)

Survey literature splits RAG into **Naive → Advanced → Modular** _architectures_, and treats re-ranking, query expansion and hybrid search as _techniques_ inside the Advanced tier.

Practitioner talks flatten both levels into one list of "strategies." Same content, different cut. Useful to know if someone asks why your list mixes them.
