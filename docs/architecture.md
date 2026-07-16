---
document: architecture
title: Bubble Architecture
version: 1.0
status: canonical
depends_on:
  - vision.md
audience:
  - Humans
  - AI Coding Assistants

instruction_to_ai: >
  This document defines Bubble's architecture and system boundaries.
  Preserve these boundaries whenever possible.
  Prefer extending existing systems over introducing new ones.
---

# Bubble Architecture

Bubble is intentionally designed as a collection of independent systems.

Each system has a single responsibility.

Systems communicate through well-defined interfaces.

Bubble should favour modularity over convenience.

No system should know more than necessary about another.

---

# High-Level Architecture

```
                   Bubble

                      │

     ┌────────────────┼────────────────┐

     │                │                │

 Importer         Archive         Interface

     │                │                │

     └──────────────┬──────────────────┘

                    │

             Search Engine

                    │

           (Future AI Librarian)

                    │

            Future Intelligence
```

The archive is the center of Bubble.

Everything either contributes information to it or retrieves information from it.

---

# System Philosophy

Bubble is built in layers.

Higher layers depend on lower layers.

Lower layers should never depend on higher layers.

```
UI

↓

Search

↓

Archive

↓

Storage
```

Future AI sits beside the archive.

It enriches it.

It does not own it.

---

# Core Systems

Bubble consists of six primary systems.

---

# 1. Importer

Responsibility:

Bring external conversation data into Bubble.

The importer understands external formats.

Bubble itself should never depend on ChatGPT's export structure.

Responsibilities:

- import ChatGPT exports
- detect conversations
- detect updated conversations
- incremental sync
- validate imported data
- hand conversations to Archive

The importer does NOT:

- search
- generate metadata
- perform AI analysis
- modify conversations

Think of it as a translator.

---

# 2. Archive

The Archive is Bubble's heart.

Everything ultimately exists here.

Responsibilities:

- store conversations
- expose conversations
- maintain relationships
- maintain IDs
- maintain history
- provide data to search

The Archive owns:

- conversations
- metadata
- user metadata
- collections
- notes
- favorites

The Archive does NOT:

- generate metadata
- search
- perform AI
- render UI

It simply stores truth.

---

# 3. Search Engine

The Search Engine is Bubble's primary user-facing system.

Every search passes through it.

Initially it performs keyword search.

Later it evolves into semantic search.

Responsibilities:

- receive queries
- search archive
- rank results
- explain relevance
- provide excerpts

Future versions may use:

- keyword search
- embeddings
- metadata
- AI reasoning

The interface should never know HOW search works.

Only that search returns results.

---

# 4. Interface

The Interface is responsible for presentation.

Nothing else.

Responsibilities:

- display conversations
- search interface
- browsing
- reading
- editing metadata
- settings

The Interface never performs business logic.

The Interface should never contain search logic.

The Interface should never contain import logic.

It only communicates with Bubble's services.

---

# 5. AI Librarian (Future)

The Librarian enriches the Archive.

It never owns it.

Responsibilities:

- summaries
- metadata
- tags
- embeddings
- relationships
- semantic understanding

The Librarian can always be replaced.

Its outputs should always be regeneratable.

---

# 6. Intelligence Layer (Future)

Future versions may include:

- archive chat
- historian
- autobiography
- pattern analysis
- timeline
- knowledge graph

These systems should consume Archive data.

They should never own Archive data.

---

# Data Ownership

Bubble intentionally separates data into three layers.

```
Original Conversations

↓

AI Metadata

↓

User Metadata
```

This separation is one of Bubble's most important architectural decisions.

---

## Layer 1

Original Conversations

Source of truth.

Immutable.

Never modified.

Everything else depends on this.

---

## Layer 2

AI Metadata

Examples:

- summaries
- tags
- embeddings
- related conversations
- concepts

Replaceable.

Regeneratable.

Never considered authoritative.

---

## Layer 3

User Metadata

Examples:

- notes
- favorites
- collections
- manual tags
- corrections

Never overwritten automatically.

Always takes precedence over AI metadata.

---

# AI Independence

Bubble never depends on a specific AI provider.

Instead Bubble depends on an abstraction.

```
Bubble

↓

AI Provider Interface

↓

OpenAI

or

Ollama

or

LM Studio

or

Future Provider
```

Bubble communicates with the interface.

Not individual providers.

This allows providers to change without affecting the rest of the application.

---

# Import Pipeline

```
Export Folder

↓

Importer

↓

Conversation Parser

↓

Archive

↓

Store Conversations

↓

Return Success
```

Future versions extend this.

```
Importer

↓

Archive

↓

AI Librarian

↓

Metadata

↓

Archive
```

Notice:

The importer never talks directly to the Librarian.

The Archive remains the center.

---

# Search Pipeline

Version 0.1

```
Query

↓

Keyword Search

↓

Archive

↓

Results

↓

Interface
```

Version 0.3

```
Natural Language Query

↓

Query Understanding

↓

Metadata

+

Keyword Search

+

Embeddings

↓

Ranking

↓

Relevant Excerpts

↓

Results
```

The UI should not change.

Only the Search Engine changes.

---

# Incremental Sync

Bubble never repeatedly imports everything.

Pipeline:

```
Import

↓

Conversation ID

↓

Exists?

↓

No

Import

↓

Yes

Compare Update Time

↓

Changed?

↓

Yes

Update Conversation

↓

Regenerate Metadata

↓

Done
```

Only changed conversations should be reprocessed.

---

# Interface Responsibilities

The UI should never know:

- how search works
- how metadata is generated
- where AI comes from
- database implementation

It should simply request:

"Search"

or

"Open Conversation"

or

"Sync"

The underlying systems perform the work.

---

# Future Expansion

Bubble should eventually support more than ChatGPT.

Future document types may include:

- Claude exports
- Gemini exports
- Markdown
- PDFs
- Journals
- Personal notes
- Research papers

To prepare for this, Bubble should gradually transition from thinking in terms of Conversations to thinking in terms of Documents.

Conversation becomes one document type.

---

# Design Constraints

When adding new systems:

Prefer extending an existing system.

Avoid introducing unnecessary services.

Keep responsibilities narrow.

Keep dependencies one-directional.

Do not mix UI with business logic.

Do not mix AI with storage.

Do not duplicate data.

Preserve architecture.

---

# Architectural Invariants

The following must always remain true.

✓ Original conversations are never modified.

✓ AI metadata is replaceable.

✓ User metadata is never automatically overwritten.

✓ Search is independent of the UI.

✓ AI providers are replaceable.

✓ The Archive owns the data.

✓ Every feature ultimately exists to improve rediscovery.

---

# Decision Framework

When implementing a feature ask:

Which existing system should own this?

If the answer is unclear:

Do not create a new system immediately.

First ask whether an existing one can reasonably be extended.

Bubble should grow through evolution.

Not proliferation.

---

# Message to Future Contributors

Bubble is intentionally being built slowly.

Resist the temptation to implement future roadmap features early.

Simple architecture today creates flexibility tomorrow.

The Archive is the foundation.

Protect it.

Everything else can evolve.