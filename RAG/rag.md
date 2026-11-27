---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-size: 27px;
    color: #0f172a;
  }
  h1 { color: #0f172a; }
  h2 { color: #1e293b; border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
  img { display: block; margin: 0 auto; }
  strong { color: #7c3aed; }
  section.lead { text-align: center; }
  section.danger h2 { color: #991b1b; border-bottom-color: #fecaca; }
  section.demo { background: #0f172a; color: #fff; text-align: center; }
  section.demo h1 { color: #fff; }
  section.demo strong { color: #7dd3fc; }
  section.backup { background: #f8fafc; }
  section.backup h2 { color: #64748b; }
---

<!-- _class: lead -->

# RAG

### Three strategies, and how to secure them

**Badr Aldien Soliman**

---

## Why RAG

The model doesn't know your tickets, your docs, your contracts.

❌ **Retrain it** — slow, expensive, stale next month

✅ **Look it up at question time** — that's RAG

> Nothing is trained. Documents are indexed and searched.

---

## The shape of every RAG system

![w:1080](images/rag-pipeline.svg)

---

## Strategy 1 — Re-ranking

![w:1080](images/reranker.png)

---

## Re-ranking — what it costs you

> ✅ Significantly better precision, more knowledge considered without overwhelming LLM

> ❌ Slightly slower than pure vector search, uses more compute

### Skip it if your corpus is small and clean enough that the right answer already lands in the top 3.

---

## Strategy 2 — Agentic RAG

![w:700](images/ai-agent.png)

---

## Agentic — how it works

```python
# Agent decides which tools to use
agent = RAGAgent(tools=[vector_search, sql_query, web_search, file_reader])

query = "What were Q2 sales for ACME Corp?"

# Agent reasoning:
# 1. Checks if structured data needed → use SQL tool
result = agent.sql_tool("SELECT revenue FROM quarterly_sales WHERE company='ACME' AND quarter='Q2'")

# If insufficient, agent tries another tool
if not result.complete:
    result += agent.vector_search("ACME Q2 financial performance")
```

---

## Strategy 3 — Query Expansion

![w:1030](images/pipeline.png)

---

## Query Expansion — WHEN

### When to use it

> Use when users provide short, ambiguous, or poorly-worded queries. Ideal for keyword-based retrieval systems that need semantic variations.

### When NOT to use it

> Avoid when queries are already specific and well-formed. Skip if latency is critical or when operating under strict cost constraints.

---

<!-- _class: lead -->

# Securing RAG

### Your knowledge base is now part of your prompt.

---

<!-- _class: danger -->

## Threats

### 1. Indirect Prompt Injection (Data Poisoning)

How it works: When the vector DB retrieves that poisoned document, the LLM reads those instructions and follows them.

### 2. Unauthorized Data Access (Privilege Escalation)

How it works: A low-level employee asks, "What are the executive salaries for next year?" If the vector DB doesn't filter search results by user permissions, the AI retrieves secret files and summarizes them.

### 3. Context & Data Leakage (Hallucinations + Output Exposure)

How it works: An external user asks clever probing questions, and the AI inadvertently exposes PII (Personally Identifiable Information), API keys, or proprietary source code retrieved from internal context.

---

<!-- _class: demo -->

# Demo

### Prompt injection

**1.** Ask → normal answer

**2.** Plant the ticket → ask again

**3.** Switch to Secure

---

## Three layers of defence

![w:1080](images/defence.svg)

---

<!-- _class: lead -->

## Takeaways

**1.** Start with re-ranking.

**2.** Retrieved text is untrusted input.

**3.** Defence is per-stage — no single control secures RAG.
