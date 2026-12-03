# english-quiz-api

**Quiz infrastructure for English learning.** An HTTP service that generates quiz content with LLMs, stores it ahead of time and serves it to any client that holds an API key.

## Overview

Calling an LLM every time a learner asks for a question is slow, costs money on each request and sometimes returns broken output. This service does the generation in the background, validates the result and keeps it in PostgreSQL, so serving a question is a database read.

It owns the content: questions, reading passages, topics, runtime configuration and generation costs. It does not manage learners. Profiles, streaks, scores and the chat or app interface belong to the clients.

## Highlights

- **Pre-generated question pool.** Questions are grouped by CEFR level (A1 to B2), topic and quiz type, and refilled on a schedule, on demand or in bulk.
- **11 quiz types.** Vocabulary, fill in the blank, phrase, conversation, description, synonym, slang, odd one out, paragraph, idiom and collocation.
- **Structured, validated output.** Every LLM response must match a Zod schema before it is stored.
- **AI review with human approval.** A model solves and audits a question, proposes a fix, and an admin decides whether it replaces the original.
- **Sibling questions.** New variants test the same word or idiom in a fresh context.
- **Reading comprehension.** Short daily or academic passages, with question types chosen by CEFR level.
- **Beginner mode.** Separate content up to B1, with at most four answer options.
- **Multi-tenant access.** Each client has its own API key and an allow-list of topics and quiz types.
- **Runtime configuration.** Pool sizes, quiz distribution, job flags and schedules change without a restart.
- **Model routing and cost tracking.** Models and providers are managed per generation context, and batch generation runs record tokens and USD cost.

## Tech stack

![Tech stack: Bun, TypeScript, Docker, ElysiaJS, Zod, Better Auth, Resend, PostgreSQL, Drizzle ORM, Redis, OpenRouter, BullMQ, Winston](docs/diagrams/tech-stack.svg)

## Architecture

A single Bun process serves the HTTP API and runs the background workers. Both use the same domain services.

![System architecture](docs/diagrams/architecture.svg)

## Key flows

### Serving a question

The request is authenticated, checked against the tenant's grants and answered with a random question from the pool. Serving never calls an LLM, and clients can pass the ids they have already seen to avoid repeats.

![Sequence of serving a question](docs/diagrams/serving-sequence.svg)

### Refilling the pool

Three triggers share one path. Scheduled runs work within a budget and start with the buckets that are furthest below target.

![Question pool refill flow](docs/diagrams/pool-refill.svg)

### AI review with human approval

The reviewing model is told to solve the question from the learner's view first and then compare it with the answer key, to catch ambiguous or wrong answers. Nothing in the pool changes until an admin approves.

![Review lifecycle](docs/diagrams/review-lifecycle.svg)

### Reading comprehension pipeline

Each question gets its own prompt and LLM call. A passage receives a complete set of questions or none at all.

![Reading comprehension pipeline](docs/diagrams/reading-pipeline.svg)
