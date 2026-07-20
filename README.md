Halo Mantive

This is Halo Mantive the AI CRM Platform

Halo Mantive is a full-stack AI omnichannel customer engagement platform built as a TypeScript monorepo. 

It provides a unified dashboard for managing sales and customer support conversations across WhatsApp, Telegram, Web Chat, and e-commerce chat channels.

The platform includes a Fastify-based API backend, a Next.js dashboard frontend, shared TypeScript contracts, and a Prisma/PostgreSQL database layer. Incoming messages from different channels are normalized into a shared inbox model, allowing agents and AI automation to handle conversations consistently regardless of the source channel.

Technically, Halo Mantive supports:

Omnichannel webhook ingestion for WhatsApp, Telegram, Web Chat, and e-commerce chat.

Unified inbox architecture for normalized conversations and messages.

AI agent configuration with provider-agnostic LLM support.

Support for DeepSeek, OpenAI, OpenRouter, Groq, and custom OpenAI-compatible endpoints.

Knowledge base module for business-specific AI context.

Channel management module for configuring communication endpoints.

Prisma schema and migrations for PostgreSQL persistence.

Development fallback repositories using in-memory storage for local testing.

Monorepo structure with shared contracts between API and frontend.

Next.js admin dashboard for conversation, channel, knowledge, and agent management.

Fastify REST API with modular route architecture.

Docker Compose setup for local PostgreSQL development.
