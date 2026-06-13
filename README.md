# Portfolio — Ratchawin Saithong (Winter-107R)

> Junior Software Engineer · Java · Spring Boot · AI/RAG

---

## Why I Got Into RAG

I kept running into the same wall with LLMs: ask one about something recent and it
confidently makes things up. The model only knows what was in its training data, so
anything after that cutoff is a guess — and a confident guess is called a **hallucination**.

For anything money-related, like reading crypto news to gauge risk, a confident wrong
answer is worse than no answer. That sent me down the rabbit hole of **Retrieval-Augmented
Generation (RAG)** — and `crypto-news-analyst` is me building one end to end to actually
understand how it holds together.

```
WITHOUT RAG:
  You → "What are BTC risks today?"
  LLM  → answers from old training data ← may be stale / made up

WITH RAG:
  You  → "What are BTC risks today?"
  App  → fetches today's real news first
  LLM  → answers using that news ← grounded in something real
```

---

### RAG in One Picture

```
NEWS COMES IN (Kafka)
     │
     ▼
┌─────────────┐     ┌──────────────────┐
│  MySQL DB   │     │  Vector / Keyword│
│  (store it) │────►│  Index (find it) │
└─────────────┘     └────────┬─────────┘
                             │ top-K chunks
                             ▼
USER ASKS A QUESTION ──► RETRIEVER ──► LLM ──► GROUNDED ANSWER
                                  ▲
                           only relevant
                           news goes in
```

**RAG = search first, then generate.** The LLM only sees *retrieved facts*, so it can't
hallucinate about things it was never shown. Simple idea, surprisingly deep to build well.

---

### The Papers I Read While Building This

These are the ones that actually shaped how I think about the project. I've tried to
describe each by what it really argues — not by how convenient it would be.

#### 1. The paper that named RAG — Lewis et al., 2020
**"Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"**
arXiv: [2005.11401](https://arxiv.org/abs/2005.11401) · NeurIPS 2020 · Facebook AI Research

- The original RAG paper. Combines **parametric memory** (the LLM's weights) with
  **non-parametric memory** (a dense vector index of Wikipedia).
- Set state-of-the-art on three open-domain QA tasks and generated more factual,
  specific text than an LLM-only baseline.
- **What I took from it:** the parametric/non-parametric split is the whole mental model —
  the LLM reasons, an external store remembers. My project mirrors that: LLM for the
  answer, MySQL + vector index for the memory.

#### 2. RiskTagger — an agent for crypto AML, 2025
**"RiskTagger: An LLM-based Agent for Automatic Annotation of Web3 Crypto Money Laundering Behaviors"**
arXiv: [2510.17848](https://arxiv.org/abs/2510.17848) · Oct 2025

- *Not* a RAG paper — it's a multi-module **agent**: a key-clue extractor, a multichain
  fetcher with a laundering-behavior reasoner, and a data explainer that writes
  auditor-friendly output.
- Tested on the Bybit hack (largest crypto theft on record): 100% clue extraction,
  84.1% agreement with expert judgment, 90% explanation coverage.
- **What I took from it:** the goal of *explaining* a risk call, not just labeling it,
  and the idea that crypto-risk reasoning should be grounded in real on-chain/news data.
  My symbol-aware retrieval (below) is my own take on grounding, not from this paper.

#### 3. RAG over crypto news with a fine-tuned Mistral, 2025
**"Multilevel Analysis of Cryptocurrency News using RAG Approach with Fine-Tuned Mistral Large Language Model"**
arXiv: [2509.03527](https://arxiv.org/abs/2509.03527) · Aug 2025

- Fine-tunes Mistral 7B (4-bit, PEFT/LoRA) and layers RAG on top to produce graph + text
  summaries, sentiment, and JSON, then stacks those into higher-level reports.
- Argues that representing news as a **knowledge graph** sharply cuts hallucination.
- **What I took from it:** confirmation that RAG over a live crypto-news feed is a real,
  studied approach — and a future direction (graph representation) I'd like to try once
  the keyword/vector baseline is solid.

#### 4. Agentic RAG — a survey, 2025
**"Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG"**
arXiv: [2501.09136](https://arxiv.org/abs/2501.09136) · Jan 2025

- Surveys how autonomous agents (reflection, planning, tool use, multi-agent) plug into
  the RAG pipeline, with a taxonomy by agent count, control structure, and autonomy.
- Covers finance among its application areas.
- **What I took from it:** my `QueryInsightService` is the simplest end of that spectrum —
  a fixed **cache → retrieve → generate → cache** flow. Knowing the agentic end exists
  tells me where this could grow (adaptive retrieval, deciding *when* to retrieve at all).

#### 5. The standard RAG survey — Gao et al., 2023/24
**"Retrieval-Augmented Generation for Large Language Models: A Survey"**
arXiv: [2312.10997](https://arxiv.org/abs/2312.10997) · widely cited reference

- The map everyone uses: **Naive vs Advanced vs Modular RAG**, broken into retrieval,
  generation, and augmentation.
- Drives home that retrieval quality (chunking, indexing) often matters more than raw
  model size, and that keyword baselines hold up well on domain-heavy text.
- **What I took from it:** my `KeywordVectorAdapter` is deliberately the "Naive RAG"
  keyword baseline — and it's behind a port, so swapping in ChromaDB/Pinecone later moves
  it toward Advanced RAG without touching business logic.

---

### RAG vs The Alternatives

```
APPROACH          │ Good at          │ Bad at                  │ Cost
──────────────────┼──────────────────┼─────────────────────────┼──────────
Pure LLM prompt   │ General answers  │ Recent facts, hallucin. │ Low
Fine-tuning       │ Domain style     │ Real-time, expensive     │ $$$
Pure retrieval    │ Exact match      │ Reasoning, synthesis     │ Low
RAG (this)        │ Reasoning +      │ Needs a good retrieval  │ Medium
                  │ fresh facts      │ pipeline                 │
```

RAG fits crypto news well because: the news changes hourly (fine-tuning can't keep up),
risk answers need *reasoning over* facts (pure retrieval can't), and the same questions
repeat (so a cache makes it cheap).

---

### Why I Built It on Clean Architecture

```
Swap the vector backend WITHOUT touching business logic:

KeywordVectorAdapter ──► VectorStorePort ◄── QueryInsightService
                                  ▲
ChromaDbAdapter ─────────────────┤  (future)
PineconeAdapter ─────────────────┘  (future)
```

The domain never imports infrastructure, and the whole RAG pipeline lives in
`QueryInsightService`. Swap the retriever and the business logic doesn't change — just the
speed/accuracy tradeoff. That separation is what let me start with a keyword baseline and
keep the door open to a real vector DB.

---

## Projects

| Project | Stack | Reading that shaped it |
|---|---|---|
| [crypto-news-analyst](crypto-news-analyst/) | Java 21 · Spring Boot 3 · Kafka · Redis · Spring AI | RAG survey arXiv:2312.10997 · Lewis et al. arXiv:2005.11401 |

---

## Resume

- [Ratchawin_Saithong_Binance_v2.docx](Ratchawin_Saithong_Binance_v2.docx) — one page

---

## Author

Ratchawin Saithong · [github.com/Winter-107R](https://github.com/Winter-107R) · jakkapat.chongsuwat@gmail.com
</content>
