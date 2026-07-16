---
document: roadmap
title: Bubble Roadmap
version: 1.0
status: canonical

depends_on:
  - vision.md
  - architecture.md

audience:
  - Humans
  - AI Coding Assistants

instruction_to_ai: >
  This roadmap defines Bubble's staged development plan.
  Each version intentionally solves one problem well.
  Do not implement future-version features unless explicitly requested.
---

# Bubble Development Roadmap

Bubble is intentionally being built incrementally.

Each version has one primary objective.

Each version should be complete and enjoyable to use before moving to the next.

Architecture should always anticipate future versions.

Implementation should only target the current version.

---

# Development Philosophy

Bubble is not built by implementing every feature at once.

Bubble grows like a library.

Foundation first.

Intelligence later.

Analysis last.

The order matters.

---

# Version Progression

```
v0.1

Archive

↓

v0.2

Librarian

↓

v0.3

Semantic Search

↓

v0.4

Collections

↓

v0.5

Archive Chat

↓

v0.6

Timeline

↓

v0.7

Pattern Analysis

↓

v1.0

Historian
```

Each version should feel like a meaningful upgrade.

---

# Version 0.1 — The Archive

## Mission

Build the world's nicest conversation browser.

The goal is NOT intelligence.

The goal is to create an excellent foundation.

Users should already enjoy using Bubble even though no AI exists yet.

---

## Core Features

- Create Bubble desktop application
- Beautiful Bubble interface
- Import ChatGPT exports
- Incremental sync
- Store conversations
- Browse conversations
- Read conversations
- Keyword search
- Settings
- Conversation viewer

---

## Success Criteria

A user should be able to:

- launch Bubble
- import their archive
- browse conversations
- search conversations
- read conversations comfortably

If these goals are achieved,

v0.1 is complete.

---

## Explicitly Out of Scope

Do NOT implement:

- AI
- metadata generation
- semantic search
- collections
- tags
- embeddings
- summaries
- archive chat
- timelines
- knowledge graphs
- recommendations

Future architecture may prepare for these.

Implementation must not include them.

---

## Architectural Goals

v0.1 should create:

- Import pipeline
- Archive
- Search interface
- Beautiful UI
- Extensible architecture

Everything else builds upon these.

---

# Version 0.2 — The Librarian

## Mission

Bubble begins understanding conversations.

The archive becomes intelligent.

---

## Core Features

- AI Librarian
- Metadata generation
- AI summaries
- AI descriptions
- AI tags
- Embeddings
- Related conversations
- Metadata editing
- Metadata regeneration

---

## Success Criteria

Every conversation can be understood independently.

Bubble should know what conversations are about.

Users should still interact primarily through browsing and keyword search.

Semantic search is not yet required.

---

## Architectural Goals

Create Bubble's metadata layer.

Prepare for semantic search.

---

# Version 0.3 — Semantic Search

## Mission

Search becomes conversational.

Users stop searching with keywords.

Users begin searching with intent.

---

## Core Features

- Natural language search
- Hybrid search
- Metadata-assisted ranking
- Embedding search
- Relevance explanations
- Relevant excerpts
- Search highlighting

---

## Success Criteria

A user can type:

> "Show conversations where I researched Germany."

without needing tags.

Search results should feel intelligent.

---

## Architectural Goals

Bubble's primary interface becomes search.

---

# Version 0.4 — Collections

## Mission

Allow users to organise conversations without traditional folders.

Collections represent ideas rather than locations.

---

## Core Features

- Saved searches
- Collections
- Favorites
- Manual notes
- Manual tags
- Collection editing

---

## Success Criteria

Users should begin building their own archive structure.

Collections should work naturally alongside semantic search.

---

# Version 0.5 — Archive Chat

## Mission

Bubble becomes capable of reasoning across multiple conversations.

The AI no longer understands conversations individually.

It understands the archive.

---

## Core Features

- Chat with archive
- Folder summaries
- Cross-conversation reasoning
- Topic summaries
- Project summaries
- Learning summaries

---

## Example Questions

> Why did I become interested in ophthalmology?

> Summarise everything I learned about pulmonary physiology.

> Which programming projects have I abandoned?

---

## Success Criteria

Bubble should answer questions that require reading dozens or hundreds of conversations.

---

# Version 0.6 — Timeline

## Mission

Visualise memory across time.

Bubble should begin showing intellectual evolution.

---

## Core Features

- Timeline
- Project evolution
- Topic evolution
- Interest history
- Search through time
- Historical milestones

---

## Example Questions

> When did I first become interested in Germany?

> How has my writing changed?

---

# Version 0.7 — Pattern Analysis

## Mission

Bubble becomes capable of identifying recurring behavioural patterns.

Rather than retrieving memories,

Bubble begins interpreting them.

---

## Core Features

- Behavioural patterns
- Writing analysis
- Learning patterns
- Recurring interests
- Decision patterns
- Curiosity analysis
- Study habits

---

## Example Questions

> What mistakes do I repeatedly make?

> Which topics do I revisit most often?

> What kinds of projects do I usually abandon?

---

# Version 1.0 — The Historian

## Mission

Bubble becomes capable of producing a coherent historical narrative of a person's intellectual development.

Not a diary.

Not a journal.

A historical analysis.

---

## Core Features

- Intellectual autobiography
- Major life phases
- Turning points
- Evolution of opinions
- Personal growth
- Completed projects
- Abandoned projects
- Behavioural evolution
- Long-term summaries

---

## Example Questions

> Tell me the story of how I became interested in medicine.

> Describe the evolution of my thinking over the last five years.

> What themes have defined my conversations?

---

# Long-Term Vision

Bubble should eventually support additional document types.

Possible future sources include:

- Claude exports
- Gemini exports
- Markdown
- PDFs
- Personal journals
- Notes
- Research papers

The architecture should support this naturally.

These features are intentionally not scheduled.

---

# Release Philosophy

A version is complete when:

- Its primary objective has been achieved.
- The user experience feels polished.
- The architecture remains clean.
- Future versions remain easy to build.

Features should never be added simply because they are easy to implement.

Every feature must support Bubble's long-term vision.

---

# AI Contributor Guidelines

When implementing Bubble:

Always identify the current target version.

Do not implement future roadmap features.

Prefer building extension points over incomplete functionality.

When uncertain, ask:

> "Is this a feature for this version or a future version?"

If it belongs to a future version,

leave the necessary architectural hooks,

but do not implement the feature itself.

---

# Final Note

Bubble is a long-term project.

The goal is not to build everything quickly.

The goal is to build something that still feels coherent five years from now.

Every version should feel like Bubble.

Not like a collection of unfinished ideas.