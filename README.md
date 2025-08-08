# Otio.ai – AI-Driven Knowledge Workspace (System Architecture Overview)

This document outlines the system design, architectural decisions, and modular structure of **Otio.ai** — an AI-first platform I built to help users interact with their own documents, media, and web content using generative AI.

---

## The problems i set out to solve

Modern users are overwhelmed with content scattered across:

- PDFs, web pages, meeting transcripts, audio/video recordings
- Notes and chat histories that lack context or searchability

They want a **personal AI workspace** that:

- Understands their data
- Lets them ask natural questions
- Helps them write content with their own source material
- Works instantly — no model training or setup

---

## Solution Summary

![High-level diagram](./diagrams/high-level.png)

Otio.ai is a full-stack AI SaaS platform where:

- Users upload or link content (PDFs, URLs, MP3s, videos)
- AI extracts the text, indexes it in vector memory (Qdrant)
- Users ask questions or write documents with AI using their own data
- Results appear in an interactive rich-text editor

---

## System Design Overview

![Low-level diagram](./diagrams/in-depth.png)

The architecture is built to be **modular, scalable, and async-first**. Here’s the high-level breakdown:

### Auth & User Management

- Google OAuth via Passport.js strategy
- Role-based access control (Free vs Pro)
- Modular `AuthModule` in NestJS

### Project & Content Flow

- Free users: 1 project, limited chats
- Pro users: unlimited usage
- Users can upload:
  - PDFs, Docs, URLs, YouTube/Vimeo, MP3, video files
- All uploads are routed via the **Document Ingestion Pipeline**

---

## Document Ingestion Pipeline (Async)

Built as an event-driven flow using Redis queues:

1. **Scraper Service (NestJS + Puppeteer)**  
   Crawls and extracts text from URLs, including metadata and page structure
2. **Transcriber Service (Whisper or equivalent)**  
   Converts video/audio to text
3. **Summarizer Service (Gene API)**  
   Summarizes long-form web content
4. **Chunker & Embedder**  
   Uses LangChain to chunk text and create vector embeddings
5. **Storage**  
   Embeddings are stored in **Qdrant**, linked to user/project context

---

## Chat & Contextual AI

- Conversations are scoped to a project or documents that user has selected.
- Context pulled dynamically from Qdrant (top-N matches)
- Prompt templates enrich user questions with retrieved context
- Streaming response rendered in **Tiptap Editor**, allowing inline edits and citations

---

## Billing & Subscription

- Stripe Checkout session integrated into its own `SubscriptionModule`
- Webhooks for plan changes, upgrade events
- RBAC enforced at middleware and query layer

---

## Notifications

- SendGrid used for transactional email (welcome, upgrade, limits, feedback)
- Abstracted into `NotificationService`, swappable in future

---

## Tech Stack

| Layer           | Tech                                           |
| --------------- | ---------------------------------------------- |
| Frontend        | React, Vite, Zustand, Tailwind, Tiptap, Shadcn |
| Backend         | NestJS, PostgreSQL, Redis, Stripe, SendGrid    |
| AI Integration  | OpenAI Router, LangChain, got-embeddings       |
| Vector DB       | Qdrant                                         |
| Async Jobs      | Redis Queue (BullMQ)                           |
| Scraper Service | Puppeteer + NestJS                             |
| Hosting         | Docker + GitHub Actions CI/CD                  |

---

## Modularity in Practice

Each feature is implemented as its own **NestJS module**:

- Fully encapsulated logic, DTOs, and guards
- Independent testing and versioning
- Plug-and-play architecture with clear boundaries

Example modules:

```
- /auth
- /projects
- /documents
- /embeddings
- /chat
- /billing
- /notifications
- /scraper (standalone service)
```

---

## Deployment & DevOps

- CI/CD with GitHub Actions (type checks, tests, build, Dockerize)
- Config-driven env setup per deployment target
- Redis + Qdrant + Postgres as separate services for scalability
- Logging and monitoring hooks in place with Sentry

---

## Design Principles Followed

- **Separation of concerns**: clear domain boundaries
- **Event-driven design**: async jobs decouple UX from heavy compute
- **Scalable from day 1**: clean layering, service isolation, feature flags with launchdarkly
- **Built for iteration**: CI/CD pipelines, local-first dev, structured logging

---

## Why It Matters

This architecture enables:

- Fast onboarding (zero setup for users)
- Secure handling of private content
- AI that's truly **context-aware**
- Scalable growth as user data and compute grows

---
