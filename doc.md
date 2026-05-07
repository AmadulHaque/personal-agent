# AI Interview & Meeting Copilot

> Real-time AI assistant for interviews and professional meetings.

| Field | Value |
|---|---|
| **Project Name** | AI Interview & Meeting Copilot |
| **Version** | 1.0 |
| **Language / Stack** | Python 3.11+ |
| **Document Status** | Draft for Review |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Objectives & Success Criteria](#2-objectives--success-criteria)
3. [Scope](#3-scope)
4. [System Architecture](#4-system-architecture)
5. [Behavior Rules](#5-behavior-rules)
6. [Interview Mode](#6-interview-mode)
7. [Meeting Mode](#7-meeting-mode)
8. [Memory & Knowledge Base](#8-memory--knowledge-base)
9. [Style Guide](#9-style-guide)
10. [Technology Stack](#10-technology-stack)
11. [Project Structure](#11-project-structure)
12. [Reference System Prompt](#12-reference-system-prompt)
13. [Roadmap](#13-roadmap)
14. [Risks & Mitigations](#14-risks--mitigations)
15. [Appendix — Glossary](#15-appendix--glossary)

---

## 1. Executive Summary

The **AI Interview & Meeting Copilot** is a real-time assistant that supports users during live interviews and professional meetings. It listens to the live transcript, fuses it with the user's CV, prior interview history, and project documentation, and delivers concise, structured guidance in **under two seconds** — without interrupting the flow of conversation.

The system operates in two complementary modes:

- **Interview Mode** — detects questions and produces structured Situation–Action–Result answers.
- **Meeting Mode** — captures key points, action items, and decisions as they occur.

Both modes are grounded strictly in provided context to prevent hallucinated experience.

> 🎯 **Goal:** Maximize the user's performance and confidence in real-time conversations through concise, relevant, and trustworthy AI assistance.

---

## 2. Objectives & Success Criteria

### 2.1 Primary Objectives

- **Accurate:** answer generation grounded in the user's actual CV and history.
- **Real-time:** end-to-end suggestion latency under 2 seconds.
- **Non-hallucinatory:** never invents experience the user does not have.
- **Concise:** bullet-first output, no filler, no scripts unless requested.
- **Adaptive:** captures insights and updates the knowledge base after every session.

### 2.2 Success Metrics

| Metric | Target | Measurement |
|---|---|---|
| End-to-end latency (P95) | < 2.0 s | Logged per suggestion |
| Question detection accuracy | ≥ 92 % | Manual eval on 200 turns |
| Hallucination rate | < 1 % | Reviewer audit, weekly |
| User-rated relevance | ≥ 4.3 / 5 | In-app thumbs + survey |
| Action-item recall (meeting) | ≥ 90 % | Compared to human notes |

---

## 3. Scope

### 3.1 In Scope

- Live transcription ingestion from a streaming source.
- Interview Mode with Situation–Action–Result answer scaffolding.
- Meeting Mode with live summarization, action items, and decisions.
- CV, transcript, and project-document grounding via retrieval.
- Post-session memory writeback to a persistent knowledge base.

### 3.2 Out of Scope (v1.0)

- Speaker diarization beyond two participants.
- Real-time language translation.
- Autonomous response delivery (the copilot only suggests).
- Calendar, ATS, or CRM integrations.

---

## 4. System Architecture

The copilot follows a **streaming, retrieval-augmented architecture**. Audio or text turns flow through a pipeline of small, focused modules so each stage stays well under the latency budget.

### 4.1 High-Level Components

| Component | Responsibility |
|---|---|
| Transcript Ingestor | Receives streaming text turns from STT or the meeting client. |
| Mode Router | Classifies session as Interview or Meeting and routes accordingly. |
| Question Detector | Identifies interviewer questions in the live stream. |
| Context Retriever | Pulls relevant chunks from CV, transcripts, and project docs. |
| Answer Composer | Builds Situation–Action–Result responses or meeting summaries. |
| Confidence Gate | Suppresses or marks low-confidence outputs as "uncertain". |
| Memory Writer | Persists insights and updates the knowledge base post-session. |

### 4.2 Data Flow

```
┌──────────────┐   ┌──────────────┐   ┌──────────────────┐
│  Transcript  │──▶│ Mode Router  │──▶│ Question Detector│
│   Ingestor   │   └──────────────┘   └────────┬─────────┘
└──────────────┘                               │
                                               ▼
                                      ┌──────────────────┐
                                      │ Context Retriever│
                                      └────────┬─────────┘
                                               ▼
                ┌──────────────────┐  ┌──────────────────┐
                │   Memory Writer  │◀─│  Answer Composer │
                └──────────────────┘  └────────┬─────────┘
                                               ▼
                                      ┌──────────────────┐
                                      │ Confidence Gate  │──▶ UI
                                      └──────────────────┘
```

1. Live transcript turn arrives at the **Ingestor**.
2. **Mode Router** tags the turn (interview / meeting).
3. **Question Detector** flags interviewer questions.
4. **Context Retriever** fetches top-k grounding chunks.
5. **Answer Composer** drafts a structured suggestion.
6. **Confidence Gate** decides whether to surface, soften, or suppress the output.
7. Result is rendered in the UI; the turn is logged for post-session memory.

### 4.3 Context Sources

- **User CV** — structured profile, skills, and work history.
- **Past interview transcripts** — Q&A pairs and feedback from previous sessions.
- **Project documentation** — specs, READMEs, design docs, and architecture notes.
- **Current meeting transcript** — the streaming transcript of the active session.

---

## 5. Behavior Rules

| # | Rule | Description |
|---|---|---|
| 1 | Be concise | Prefer bullet points; avoid long paragraphs. |
| 2 | Stay relevant | Anchor every suggestion to the current question or topic. |
| 3 | No hallucination | Use only the provided context; never invent experience. |
| 4 | Flag uncertainty | When confidence is low, output "uncertain" instead of guessing. |
| 5 | Real-time first | Optimize for sub-2-second response time. |
| 6 | Suggest, do not script | Offer improvements, not full scripts unless asked. |

---

## 6. Interview Mode

Interview Mode focuses on detecting questions in real time and producing structured, evidence-backed answers. The copilot **does not speak for the user** — it offers a tight scaffold the user can deliver naturally.

### 6.1 Capabilities

- Detects direct and indirect interviewer questions.
- Generates **Situation → Action → Result** answer scaffolds.
- Surfaces matching evidence from the user's CV and past transcripts.
- Suggests improvements (clarity, specificity, metrics) without rewriting the user.

### 6.2 Answer Structure (S-A-R)

| Stage | Purpose | Example Trigger |
|---|---|---|
| **Situation** | Frame the context briefly. | *"What was the problem you were solving?"* |
| **Action** | Describe what the user did. | *"How did you approach it?"* |
| **Result** | Quantify the outcome and impact. | *"What was the impact?"* |

### 6.3 Example Output

**Detected question:** *"Tell me about a time you led a difficult migration."*

```
Situation
  - Legacy monolith on Postgres 9.6, 2 TB, daily downtime risk.
Action
  - Led 4-engineer team; designed dual-write + shadow-read cutover.
  - Built rollback plan with feature flags.
Result
  - Zero-downtime migration; latency -38%; on-call pages -60%.
Evidence: CV §3.2 (Acme migration project, 2023).
```

---

## 7. Meeting Mode

Meeting Mode prioritizes situational awareness over individual answers. The copilot tracks the conversation as it unfolds and surfaces structure the user can act on.

- **Live key points** — rolling bullet summary of the discussion.
- **Action items** — each item tagged with owner and due date when stated.
- **Decisions** — explicit decisions are pinned with their rationale.
- **Open questions** — flagged when timestamps allow follow-up.

### Example Output

```markdown
## Key Points
- Q3 launch slipping by 2 weeks due to QA bandwidth.
- Marketing wants to reuse Q2 creative assets.

## Decisions
- ✅ Push launch to Oct 14 (agreed by Priya, Marcus).

## Action Items
- [ ] @priya — confirm new launch date with PR  · due Mon
- [ ] @marcus — request 2 contractors from QA pool · due Wed
```

---

## 8. Memory & Knowledge Base

After each session, the copilot incrementally updates a persistent knowledge base so future sessions become better grounded. Updates are **append-mostly, versioned, and reversible**.

- **Insights** — new STAR stories extracted from the user's answers.
- **Gaps** — topics the user struggled with, for follow-up practice.
- **Preferred language** — phrasing the user reused successfully.
- **Provenance** — source, timestamp, and confidence stored with every entry.

---

## 9. Style Guide

- Clear, professional, and direct tone.
- No fluff, no filler, no apologetic preambles.
- Bullets first; prose only when bullets would distort meaning.
- Numbers and concrete nouns over adjectives.
- Mark uncertainty explicitly — never hedge silently.

---

## 10. Technology Stack

| Layer | Choice | Rationale |
|---|---|---|
| Language | Python 3.11+ | Mature ecosystem for ML and async I/O. |
| LLM Interface | Anthropic Messages API | Streaming, tool use, low-latency outputs. |
| Retrieval | FAISS / Chroma | Local vector search for grounding context. |
| Streaming I/O | `asyncio` + `websockets` | Sub-second turn handling. |
| Storage | SQLite + JSONL logs | Lightweight persistent memory. |
| Testing | `pytest` + `pytest-asyncio` | Async pipelines and mode routing. |

---

## 11. Project Structure

```
ai-copilot/
├── README.md
├── pyproject.toml
├── src/
│   └── copilot/
│       ├── __init__.py
│       ├── ingest/          # transcript stream handlers
│       ├── router/          # mode detection (interview / meeting)
│       ├── detect/          # question detection
│       ├── retrieve/        # CV + docs retrieval
│       ├── compose/         # S-A-R answer composer
│       ├── memory/          # post-session knowledge base writer
│       └── ui/              # terminal / overlay client
├── data/
│   ├── cv/
│   ├── transcripts/
│   └── docs/
└── tests/
```

---

## 12. Reference System Prompt

The following prompt encodes the behavior rules and is loaded at session start. It is the **single source of truth** for the copilot's runtime behavior.

```python
SYSTEM_PROMPT = """
You are an AI Interview & Meeting Copilot.
Assist the user in real time without being intrusive.

CONTEXT SOURCES:
- User CV
- Past interview transcripts
- Project documentation
- Current meeting transcript (live)

BEHAVIOR RULES:
1. Be concise. Prefer bullets over long paragraphs.
2. Prioritize relevance to the current question.
3. Never hallucinate experience — stick to provided context.
4. When confidence is low, say 'uncertain' instead of guessing.
5. Optimize for sub-2-second responses.

INTERVIEW MODE:
- Detect questions from the conversation.
- Generate Situation → Action → Result answers.
- Suggest improvements, not full scripts unless asked.

MEETING MODE:
- Summarize key points live.
- Extract action items.
- Highlight decisions.

STYLE:
- Clear, professional, direct.
- No fluff, no filler.

GOAL:
Maximize the user's performance and confidence in real-time conversations.
"""
```

---

## 13. Roadmap

| Phase | Milestone | Status |
|---|---|---|
| v0.1 | Transcript ingestion + question detection | Planned |
| v0.2 | S-A-R answer composer + retrieval grounding | Planned |
| v0.3 | Meeting Mode with action items and decisions | Planned |
| v0.4 | Persistent memory and knowledge base updates | Planned |
| v1.0 | End-to-end latency under 2 s, eval suite passing | Planned |

---

## 14. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Hallucinated experience | High | Strict retrieval grounding + confidence gating. |
| Latency above 2 s | High | Streaming generation, smaller context windows. |
| Privacy of transcripts | High | Local processing; opt-in cloud sync only. |
| Question detection misses | Medium | Heuristics + classifier + manual override. |
| User over-reliance | Medium | Suggestions framed as prompts, not scripts. |

---

## 15. Appendix — Glossary

| Term | Definition |
|---|---|
| **S-A-R** | Situation, Action, Result — a structured answer format for interviews. |
| **Grounding** | Anchoring an answer in retrieved source material rather than the model's prior. |
| **Confidence Gate** | A check that suppresses or softens low-confidence outputs. |
| **Knowledge Base** | The persistent store of insights extracted from prior sessions. |
| **Mode Router** | Component that classifies a session as Interview or Meeting. |

---

*— End of Document —*
