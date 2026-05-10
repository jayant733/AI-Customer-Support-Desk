# System Architecture

[Home](../README.md) · [Documentation Index](INDEX.md)

## Overview

This is a multi-tenant Rails 8 support desk backed by PostgreSQL and `pgvector`, using Hotwire (`turbo-rails` and `stimulus-rails` with `importmap-rails` and `propshaft`) for server-rendered UI without a Node build pipeline.

## Identity and Access Separation

There are two completely separate authentication domains:

1. **Tenant staff (`User` + `Membership`)**: Support staff belong to an `Organization` via `Membership` with role-based permissions (`owner`, `admin`, `agent`, `viewer`) enforced in `SupportDeskAccessPolicy` and controllers.
2. **Platform operators (`PlatformAdmin`)**: Global platform management (`/platform/*`) uses its own session flow, TOTP MFA (`PlatformTotp`), login throttling (`PlatformLoginThrottle`), and audit trail (`PlatformAuditEvent`, `PlatformSecurityEvent`). A `PlatformAdmin` does not inherit membership or ticket access inside any tenant.

## Domain Models

- **Core support**: `Organization`, `User`, `Membership`, `Customer`, `Ticket`, `TicketMessage`, `AuditEvent`
- **Knowledge base & retrieval**: `KnowledgeArticle`, `KnowledgeArticleVersion`, `KnowledgeChunk`, `KnowledgeChunkEmbedding`, `AiSearchRun`
- **TeamFlow Cloud (B2B SaaS)**: `TfWorkspace`, `TfSubscription`, `TfInvoice`, `TfActivationEvent`, `TfExportJob`, `TfApiRequestEvent`, `TfServiceIncident`
- **NovaMart Store (E-commerce)**: `NmProduct`, `NmOrder`, `NmOrderItem`, `NmPayment`, `NmShipment`, `NmShipmentItem`, `NmReturnRequest`, `NmReturnItem`, `NmWarrantyClaim`

## AI Retrieval Pipeline

AI search is read-only and assistive. It runs either synchronously or via Solid Queue (`KnowledgeAiSearchJob` + `AiSearchRun`):

1. Queries are scoped strictly to the authenticated `Organization` and approved `KnowledgeArticleVersion` records.
2. `ModalEmbeddingClient` sends queries to the `Qwen/Qwen3-Embedding-4B` endpoint (`2560`-dimensional vectors stored in `knowledge_chunk_embeddings`).
3. `KnowledgeSemanticRetrieval` fetches tenant-scoped vector candidates via `pgvector`.
4. `ModalRerankerClient` / `KnowledgeRerankedRetrieval` scores candidates with `Qwen/Qwen3-Reranker-4B`.
5. `KnowledgeRelevanceGate` and `KnowledgeAnswerabilityScopeVerifier` filter low-confidence or out-of-scope excerpts before displaying evidence to the agent.

AI results never approve knowledge articles, issue refunds, change subscriptions, or send customer replies automatically.
