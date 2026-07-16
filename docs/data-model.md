---
document: data-model
title: Bubble Data Model
version: 1.0
status: canonical

depends_on:
  - vision.md
  - architecture.md

audience:
  - Humans
  - AI Coding Assistants

instruction_to_ai: >
  This document defines Bubble's conceptual data model.
  These concepts represent Bubble's vocabulary.
  They are independent of implementation details such as databases,
  programming languages or storage formats.
---

# Bubble Data Model

This document defines Bubble's core entities.

These entities represent concepts.

They do **not** define database tables.

They do **not** define implementation.

Instead they define Bubble's shared language.

Every system inside Bubble should use these definitions consistently.

---

# Design Philosophy

Bubble models **knowledge**, not files.

A conversation is not merely text.

A collection is not merely a folder.

Metadata is not merely tags.

Every entity exists because it represents something meaningful within the archive.

---

# Core Entity Relationships

```
Archive

├── Conversations

│      ├── Messages

│      ├── AI Metadata

│      └── User Metadata

│

├── Collections

│

├── Search History

│

└── Settings
```

---

# Archive

The Archive represents the user's entire Bubble library.

It is the root object.

Everything Bubble stores belongs to exactly one Archive.

Responsibilities:

- Own conversations
- Own collections
- Own settings
- Own metadata
- Own search history

There is only one active Archive at a time.

Future versions may support multiple archives.

---

# Conversation

A Conversation represents one imported chat.

It is Bubble's primary document type.

A Conversation is immutable.

Bubble never edits its contents.

A Conversation contains:

- unique identifier
- title
- original messages
- timestamps
- AI metadata
- user metadata
- references to collections

Every imported conversation always remains recoverable.

---

# Message

A Message is a single unit within a Conversation.

Messages preserve the original order of the conversation.

Messages belong to exactly one Conversation.

Bubble never edits message content.

Messages may later contain references used by search for highlighting and navigation.

---

# AI Metadata

AI Metadata represents Bubble's understanding of a Conversation.

It is entirely replaceable.

Examples include:

- summary
- description
- topics
- concepts
- projects
- questions
- goals
- entities
- emotional tone
- reasoning style
- generated tags
- embeddings
- confidence
- related conversations

AI Metadata never replaces the original conversation.

It only enriches it.

---

# User Metadata

User Metadata represents information created manually.

Examples include:

- notes
- favorites
- manual tags
- corrections
- personal collections
- custom descriptions

User Metadata always overrides AI-generated information when conflicts occur.

Bubble never overwrites User Metadata automatically.

---

# Collection

A Collection represents a semantic grouping of conversations.

Collections are **not folders.**

Collections are conceptual.

A Conversation may belong to many Collections simultaneously.

Collections may originate from:

- user-created saved searches
- AI suggestions
- manual organisation

Collections should never duplicate conversation data.

They only reference conversations.

---

# Search Query

A Search Query represents a user's search request.

Search Queries are written in natural language.

Examples:

> Show me conversations where I researched Germany.

> Find discussions about pulmonary physiology.

Search Queries are interpreted by Bubble.

Users should never need to understand Bubble's internal metadata.

---

# Search Result

A Search Result represents Bubble's response to a Search Query.

A Search Result is **not** a Conversation.

It is a ranked explanation.

Each Search Result may contain:

- conversation reference
- relevance score
- relevance explanation
- matching concepts
- highlighted excerpt
- AI summary

Search Results should help users immediately recognise whether the conversation is the one they remember.

---

# Search Session

A Search Session begins when the user submits a query.

It ends when the user leaves the search or starts a new one.

Future versions may use Search Sessions to improve exploration features.

Examples:

- related searches
- search history
- "Take Me Deeper"

Search Sessions do not modify archive data.

---

# Import Job

An Import Job represents one synchronization event.

Its responsibilities include:

- locating conversations
- detecting changes
- importing new conversations
- updating modified conversations

Import Jobs never generate metadata.

They only update the Archive.

---

# AI Librarian

The AI Librarian is a service.

It is **not** stored data.

Its responsibility is to generate AI Metadata.

The Librarian never owns information.

It produces information.

The Archive owns everything it produces.

---

# AI Provider

An AI Provider represents the implementation used by the Librarian.

Examples include:

- OpenAI
- Ollama
- LM Studio

Bubble interacts only with the AI Provider interface.

Specific providers remain interchangeable.

---

# Document

A Document is Bubble's future abstraction.

Today:

Conversation is a Document.

Future versions may add:

- PDFs
- Markdown
- Journals
- Research papers
- Notes

Search should eventually operate on Documents rather than Conversations.

---

# Identity

Every entity should have a stable identity.

Conversations should remain identifiable across imports.

Collections should preserve identity when renamed.

Metadata should remain linked to the Conversation that generated it.

Identity should survive synchronization whenever possible.

---

# Ownership

Ownership is always explicit.

Conversation owns:

- Messages

Conversation references:

- AI Metadata
- User Metadata
- Collections

Archive owns:

- Conversations
- Collections
- Settings
- Search History

Services own nothing.

They only operate on Archive data.

---

# Mutability

Bubble intentionally distinguishes between immutable and mutable entities.

Immutable:

- Conversations
- Messages

Mutable:

- AI Metadata
- User Metadata
- Collections
- Settings

Regeneratable:

- AI Metadata

Never Automatically Modified:

- User Metadata

---

# Future Entities

The following entities are expected but intentionally excluded from Version 1.0 of this document.

Future additions may include:

- Timeline Event
- Knowledge Node
- Relationship
- Pattern
- Historical Milestone
- Memory
- Project
- Person
- Topic Graph

These concepts should be introduced only when they become independent first-class concepts.

---

# Entity Design Principles

Every new entity should satisfy three conditions.

1.

It represents a real conceptual object.

Not merely a database convenience.

---

2.

It has a single responsibility.

---

3.

It improves Bubble's understanding of the archive.

---

# Vocabulary Rules

The following words have specific meanings inside Bubble.

Conversation

One imported chat.

---

Message

One unit within a Conversation.

---

Archive

The complete Bubble library.

---

Metadata

AI-generated understanding.

---

User Metadata

Human-created information.

---

Collection

Semantic grouping.

Not a folder.

---

Search Result

Bubble's explanation of why a Conversation matched.

Not the Conversation itself.

---

Librarian

The AI responsible for understanding Conversations.

---

Document

A future abstraction representing any searchable object.

---

# Instructions for AI Contributors

When implementing Bubble:

Do not invent new entities without strong justification.

Prefer extending existing entities.

Preserve Bubble's vocabulary.

When uncertain, ask:

"Is this a new concept or merely new information about an existing concept?"

If it is merely additional information,

extend an existing entity.

Avoid unnecessary entity proliferation.

---

# Final Thought

Bubble is fundamentally a knowledge system.

These entities represent the language Bubble uses to understand memory.

Protect this vocabulary.

Future architecture, databases and implementations may evolve.

Bubble's concepts should remain stable.