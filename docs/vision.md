---
document: vision
title: Bubble Vision
version: 1.0
status: canonical
owner: Sarmad Nasim
audience:
  - Humans
  - AI Coding Assistants
priority: highest

description: >
  This document defines Bubble's identity, philosophy, architecture,
  long-term direction and non-negotiable design principles.

instruction_to_ai: >
  Read this document completely before making implementation decisions.
  If implementation conflicts with this document, this document always wins.
---

# Bubble

> *"Conversations deserve a better afterlife."*

*A semantic memory explorer for personal conversations.*

---

# Purpose of this Document

This document exists to define Bubble's identity.

It is the highest-level design document in the project.

Every architectural decision, implementation detail, UI decision and future feature should ultimately support the ideas defined here.

This document intentionally focuses on **what Bubble should become**, not how individual components are implemented.

---

# What is Bubble?

Bubble is a desktop application that transforms years of conversations into a searchable, understandable and eventually explorable personal memory archive.

Bubble is **not** another chatbot.

Bubble is **not** another ChatGPT client.

Bubble is **not** another note-taking application.

Bubble is **not** another document editor.

Bubble is an **AI Librarian**.

Its job is to quietly catalogue conversations so they can be rediscovered years later through natural language.

The goal is not to remember everything.

The goal is to make past conversations feel alive again.

---

# Core Philosophy

Traditional chat applications organise conversations chronologically.

Humans do not remember chronologically.

Humans remember through association.

When someone thinks

> "When did I first become interested in Germany?"

they rarely remember a date.

Instead they remember another idea.

> "Oh yeah...
that discussion where I compared Germany and Sweden."

Bubble should behave like memory itself.

Users should describe what they remember.

Bubble should locate where that memory exists.

Chronology is secondary.

Meaning is primary.

---

# The Bubble Experience

Opening Bubble should never feel like opening a folder full of files.

It should feel like entering a calm personal library.

Every conversation has already been catalogued.

Every idea already has context.

Everything feels organised without requiring effort from the user.

Bubble should encourage curiosity rather than productivity.

It should feel soft.

Calm.

Gentle.

Organic.

Browsing Bubble should feel like wandering through memories.

---

# Bubble's North Star

Bubble exists to answer one question better than anything else:

> **"Can I find the conversation I'm thinking of?"**

Everything else is secondary.

If a feature does not improve the user's ability to rediscover conversations, it probably does not belong in Bubble.

---

# Bubble's Mental Model

Bubble should think like a librarian.

Not like a chatbot.

Not like a search engine.

Not like a database.

The librarian:

- catalogues
- organises
- understands
- connects
- recommends

It does not replace conversations.

It understands them.

---

# The AI Librarian

The AI Librarian is Bubble's core intelligence.

It works silently in the background.

It does not interrupt users.

It does not chat with users (initially).

It does not generate conversations.

It simply reads.

For every imported conversation it attempts to understand as much as possible.

Examples include:

- summary
- short description
- topics
- concepts
- projects
- goals
- questions
- technologies
- books
- people
- countries
- medical systems
- organisations
- emotional tone
- curiosity type
- reasoning style
- confidence
- difficulty
- AI-generated tags
- semantic embeddings
- related conversations

Bubble extracts metadata for itself.

Not for the user.

The richer Bubble's understanding becomes, the more intelligent every future feature becomes.

Metadata is Bubble's memory.

---

# Metadata Philosophy

Metadata is the foundation of Bubble.

Search depends on metadata.

Collections depend on metadata.

Recommendations depend on metadata.

Timelines depend on metadata.

Knowledge graphs depend on metadata.

Pattern analysis depends on metadata.

Bubble should aggressively generate useful metadata whenever practical.

Metadata should always be considered replaceable.

The original conversations should never be considered replaceable.

---

# Search Philosophy

Search is Bubble's primary feature.

Everything else exists to improve search.

Users should never need to remember tags.

Users should never need Boolean operators.

Users should never need advanced search syntax.

Instead they simply describe what they remember.

Examples:

> Show me conversations where I researched Germany's residency pathway.

> Find discussions where I changed my mind.

> Show conversations where I was excited about ophthalmology.

> Find discussions involving pulmonary physiology and feedback loops.

Bubble should understand intent.

Natural language is the interface.

Metadata is the implementation.

---

# Search Results

Every search result should answer two questions.

## 1.

Why did Bubble return this?

## 2.

Is this the conversation I'm thinking of?

Each search result should eventually contain:

- title
- date
- relevance explanation
- matching concepts
- AI summary
- highlighted excerpt

The highlighted excerpt is extremely important.

Users recognise memories much faster from reading several sentences than from reading a title.

Whenever possible Bubble should open directly to the relevant section of a conversation rather than always starting at the beginning.

---

# Conversations

A conversation is more than text.

It is a document with an identity.

Eventually every conversation may contain:

Original Conversation

AI Metadata

User Metadata

Summary

Tags

Collections

Related Conversations

Timeline

Notes

Favorites

Confidence

Reasoning Style

Topics

Projects

Goals

Questions

Concepts

The original conversation remains untouched.

Bubble builds knowledge around conversations.

It never rewrites them.

---

# Collections

Collections are not folders.

Collections are semantic saved searches.

For example

Medicine

really means

> Everything Bubble believes relates to medicine.

Germany

really means

> Everything Bubble believes relates to Germany.

A conversation may appear inside hundreds of collections.

No duplication exists.

Collections represent ideas rather than storage locations.

---

# Manual Editing Philosophy

AI is an assistant.

Never an authority.

Every AI-generated field should eventually be editable.

Users should be able to:

- add tags
- remove tags
- edit summaries
- create notes
- override metadata
- create collections
- merge concepts

User edits always take precedence over AI-generated information.

Bubble never silently overwrites user edits.

---

# Sync Philosophy

Bubble never repeatedly imports the entire archive.

Bubble synchronises.

When a new ChatGPT export is imported Bubble detects:

- new conversations
- modified conversations

Only those conversations are reprocessed.

Everything else remains untouched.

Bubble should comfortably scale to many years of archived conversations.

---

# AI Independence

Bubble owns the archive.

The AI does not.

AI providers are replaceable.

Examples include:

- OpenAI
- Ollama
- LM Studio
- Anthropic
- Gemini
- Future local models

Bubble's architecture should never assume a specific provider.

Replacing the AI should never require rebuilding the archive.

---

# Interface Philosophy

Bubble should feel unlike traditional productivity software.

It should feel like browsing memories underwater.

Design language:

- soft
- floating
- rounded
- iridescent
- organic
- calm
- spacious

Visual inspiration:

- soap bubbles
- pearls
- water
- glass
- light
- gentle reflections

Avoid:

- sharp corners
- harsh shadows
- corporate dashboards
- enterprise aesthetics
- clutter
- visual noise

Bubble should feel beautiful before it feels powerful.

---

# Bubble MUST

Bubble MUST:

- preserve original conversations
- store original conversations separately from metadata
- store user metadata separately from AI metadata
- treat AI as replaceable
- support future semantic search
- support incremental syncing
- prefer natural language interfaces
- explain why search results matched
- preserve architecture over shortcuts
- favour modularity
- remain extensible

---

# Bubble MUST NEVER

Bubble MUST NEVER:

- modify original conversations
- permanently overwrite AI metadata
- overwrite user metadata
- depend on one AI provider
- require AI simply to browse the archive
- hide why results were returned
- lock users into proprietary formats
- implement future roadmap features early
- sacrifice architecture for speed of development

---

# Bubble Personality

Bubble should feel:

✓ Calm

✓ Curious

✓ Gentle

✓ Beautiful

✓ Intelligent

✓ Trustworthy

Bubble should never feel:

✗ Corporate

✗ Busy

✗ Mechanical

✗ Overwhelming

✗ Technical

✗ Stressful

---

# Development Philosophy

Bubble should grow incrementally.

Every version should solve exactly one problem well.

Every version should be usable.

Future architecture should be considered.

Future features should not be implemented early.

Readable code is preferred over clever code.

Maintainability is preferred over optimisation.

Architecture is preferred over shortcuts.

The current implementation roadmap is maintained in roadmap.md.

This document intentionally avoids implementation timelines.

---

# Decision Framework

Whenever multiple implementation options exist, evaluate them in this order:

1. Preserve Bubble's vision.
2. Preserve user data.
3. Preserve architecture.
4. Improve search.
5. Improve maintainability.
6. Improve user experience.
7. Improve performance.

Never sacrifice a higher priority for a lower priority without explicit justification.

---

# Definitions

Conversation

An original imported chat.

Immutable.

Never modified.

---

Metadata

AI-generated understanding of a conversation.

Regeneratable.

---

User Metadata

Metadata created manually by the user.

Never automatically overwritten.

---

Collection

A saved semantic search.

Not a folder.

---

Archive

The complete collection of conversations and metadata.

---

Librarian

The AI responsible for understanding conversations.

Not the conversational assistant.

---

Document

A future abstraction representing any searchable content.

Today this is conversations.

Tomorrow it may include PDFs, notes, journals or other documents.

---

# Instructions for AI Contributors

If you are an AI contributing to Bubble:

Read this document completely before making implementation decisions.

Do not implement future roadmap features unless explicitly instructed.

Preserve Bubble's architecture.

Prefer extensible modular solutions.

Avoid shortcuts.

Document major architectural decisions.

When uncertain, ask.

Always remember:

Bubble is not being built to demonstrate technology.

Bubble is being built to preserve and rediscover human memory.

---

# Final Statement

Bubble exists because conversations deserve a better afterlife.

Ideas should not disappear into forgotten exports.

Projects should not be rediscovered by accident.

Knowledge should not become inaccessible simply because time has passed.

Bubble transforms years of conversations into a living memory.

One that can be searched.

One that can be understood.

And eventually...

One that can tell the story of the person who created it.