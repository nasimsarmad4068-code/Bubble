---
document: glossary
title: Bubble Glossary
version: 1.0
status: canonical

depends_on:
  - vision.md
  - data-model.md

audience:
  - Humans
  - AI Coding Assistants

instruction_to_ai: >
  This document defines the canonical meaning of important terms used
  throughout Bubble. Always use these definitions consistently.
---

# Bubble Glossary

This document defines Bubble's vocabulary.

Every contributor should use these terms consistently.

If two documents use different terminology, this glossary takes precedence.

---

# Archive

The complete Bubble library.

An Archive contains conversations, metadata, collections, settings and other user information.

Everything Bubble manages belongs to an Archive.

---

# Conversation

One imported chat.

A Conversation is Bubble's primary document type.

Conversations are immutable.

Bubble never rewrites them.

---

# Message

One individual entry inside a Conversation.

Messages preserve their original order and content.

---

# Document

A generic searchable object.

Today every Conversation is a Document.

Future versions may allow PDFs, Markdown files, journals and notes to become Documents.

---

# Metadata

AI-generated understanding of a Conversation.

Examples include:

- summaries
- concepts
- topics
- embeddings
- generated tags
- relationships

Metadata is replaceable.

---

# User Metadata

Information created manually by the user.

Examples:

- notes
- manual tags
- corrections
- favorites

User Metadata always takes precedence over AI Metadata.

---

# Collection

A semantic grouping of Conversations.

Collections are **not folders**.

They behave more like saved searches.

One Conversation may belong to many Collections simultaneously.

---

# Tag

A descriptive label attached to a Conversation.

Tags exist primarily to improve Bubble's understanding.

Users are not expected to search using tags directly.

---

# Embedding

A numerical representation of semantic meaning.

Embeddings allow Bubble to compare ideas rather than exact words.

Users should never need to interact directly with embeddings.

---

# Semantic Search

Searching by meaning rather than keywords.

Users describe what they remember.

Bubble determines which Conversations best match that intent.

---

# Keyword Search

Traditional text matching.

Bubble searches for literal words or phrases.

Used in Version 0.1.

---

# Search Query

A natural language request made by the user.

Examples:

> Show me conversations about Germany.

> Find discussions where I changed my mind.

---

# Search Result

Bubble's explanation of why a Conversation matches a Search Query.

A Search Result is not a Conversation.

It references one.

---

# Relevance

Bubble's estimate of how well a Conversation satisfies a Search Query.

Relevance should always be explainable.

---

# Highlighted Excerpt

A short passage extracted from a Conversation that helps users recognise it quickly.

Its purpose is recognition.

Not summarisation.

---

# Librarian

Bubble's AI system.

The Librarian reads Conversations and generates Metadata.

It never owns data.

It only enriches it.

---

# AI Provider

The implementation powering the Librarian.

Examples:

- OpenAI
- Ollama
- LM Studio

Bubble depends on an interface rather than any specific provider.

---

# Sync

The process of updating Bubble with new exports.

Sync imports only new or modified Conversations.

It never reimports everything unnecessarily.

---

# Import

The initial process of bringing external data into Bubble.

Import creates Archive content.

---

# Archive Chat

A future feature allowing users to ask questions spanning multiple Conversations.

Distinct from the Librarian.

---

# Historian

A future intelligence layer capable of generating long-term analyses and autobiographical narratives.

The Historian consumes Metadata.

It does not generate Metadata.

---

# Pattern Analysis

The process of identifying recurring behaviours, interests or themes across the Archive.

Distinct from Search.

---

# Timeline

A chronological visualisation of Conversations, interests and personal development.

Distinct from Search.

---

# Knowledge Graph

A future representation of relationships between ideas, concepts, projects and Conversations.

---

# Bubble

Bubble is a semantic memory explorer.

It is not:

- a chatbot
- a note-taking application
- a database browser

Bubble is an AI-powered archive.

---

# AI Contributor Reminder

When introducing new terminology:

Prefer existing vocabulary.

Only introduce new terms if they represent genuinely new concepts.

Avoid synonyms.

Consistency is more valuable than clever naming.