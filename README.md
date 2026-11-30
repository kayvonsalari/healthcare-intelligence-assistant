# Healthcare Intelligence Assistant

Natural language to SQL system that lets clinicians query clinical databases without SQL expertise — with built-in safety classification, human approval gates, and full audit trails for HIPAA and GDPR compliance.

---

## The Problem

Healthcare organisations generate vast clinical data daily — patient records, lab results, treatment outcomes — but access to that data is a bottleneck. Clinicians depend on database administrators for queries, creating delays that directly affect patient care decisions. Making database access more open creates the opposite risk: uncontrolled access to protected health information, unintended data modifications, and compliance violations.

The core tension: **clinicians need fast data access; governance requires controlled, auditable data access.**

## Solution

A LangGraph-orchestrated pipeline that classifies every natural language query before execution — auto-executing safe read operations while routing risky or write operations through a human approval gate.

| Query Type | Classification | Action |
|---|---|---|
| READ | Safe | Auto-execute immediately |
| WRITE | Requires oversight | Route to human approval gate; execute only on approval |
| UNSAFE | Rejected | Block outright — no execution path |

Examples of UNSAFE queries: `DROP TABLE`, `TRUNCATE`, bulk deletes, schema modifications.

## Architecture

```
User query → NL-to-SQL translation → Query classification → 
  ├── READ: Auto-execute → return result → audit log
  ├── WRITE: HITL gate → [approve] execute → audit log
  │                    → [reject] abort → audit log
  └── UNSAFE: Reject → audit log
```

**NL-to-SQL Translation**: Converts natural language clinical questions into SQL using a LLM with schema context.

**Query Classification**: Determines READ, WRITE, or UNSAFE based on SQL structure — not LLM judgement. Deterministic parsing prevents misclassification.

**HITL Gate (LangGraph interrupt)**: Pauses the workflow for human review on WRITE-classified queries. The approver sees the original natural language question and the generated SQL before deciding.

**Audit Trail**: Every query, classification, approval/rejection decision, and execution result is logged — providing the full chain of evidence required for HIPAA and GDPR compliance audits.

## Tech Stack

- **Orchestration**: LangGraph (stateful workflow with interrupt support)
- **LLM**: OpenAI (NL-to-SQL translation)
- **Language**: Python
- **Compliance scope**: HIPAA, GDPR

## Key Design Decisions

**Classification before execution, not after**: The query is classified on its structure before any database interaction. This prevents partially-executed queries from creating compliance exposure before a human can intervene.

**Deterministic classification**: UNSAFE detection uses SQL parsing rules, not LLM judgement. LLMs can be prompted or confused; SQL grammar is not. `DROP`, `TRUNCATE`, and DDL statements are caught structurally.

**LangGraph interrupts for HITL**: The workflow literally pauses at the approval gate — the graph state is preserved and resumed only on explicit human action. This is not a "send an email and hope someone approves" pattern; it is a blocking gate with a verifiable decision record.

**Audit log as a first-class output**: The audit trail is not an afterthought. Every node writes to it. Compliance teams can reconstruct who queried what, when, with what result, and whether a human reviewed it — without relying on database query logs alone.

---

*Part of Kayvon Salari's agentic AI portfolio. [kayvonsalari.github.io](https://kayvonsalari.github.io)*

## How to run

The code is in `healthcare_hitl_assistant.ipynb`.

- The notebook was written for Google Colab (it installs its own packages in the first cells); open it there or in Jupyter and run the cells top to bottom.
- Add your OpenAI key as a Colab secret named `OPENAI_KEY`.
- No data is stored in this repo. The notebook downloads the public Synthea sample dataset (synthetic patients, not real people) from synthetichealth.github.io and builds a local `healthcare.db` from it.
