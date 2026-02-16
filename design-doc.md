# Technical Design Document — TARIA LLM Governing Layer

**Version:** 0.1 (MVP)
**Date:** 2026-02-15
**Status:** Draft

---

## Table of Contents

1. [Overview](#1-overview)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [Architecture](#3-architecture)
4. [Data Flow](#4-data-flow)
5. [Command Schema](#5-command-schema)
6. [LLM Abstraction Layer](#6-llm-abstraction-layer)
7. [Governance & Brand Enforcement Engine](#7-governance--brand-enforcement-engine)
8. [Safety Model](#8-safety-model)
9. [Conversation Manager](#9-conversation-manager)
10. [TARIA Engine Integration](#10-taria-engine-integration)
11. [RTL Support](#11-rtl-support)
12. [Performance Budget](#12-performance-budget)
13. [Observability](#13-observability)
14. [API Surface](#14-api-surface)
15. [Configuration Schema](#15-configuration-schema)
16. [Security Considerations](#16-security-considerations)
17. [Deployment Model](#17-deployment-model)
18. [Open Questions](#18-open-questions)
19. [Milestones](#19-milestones)

---

## 1. Overview

### 1.1 What is TARIA?

TARIA is a high-performance, database-free publishing engine built on a file-based architecture (JSON + Markdown). Each site is isolated at the filesystem level, rendered through a hardened PHP runtime, and delivered CDN-first. It supports pages, blogs, galleries, podcasts (RSS), and ecommerce — all exportable as clean archives.

Philosophy: **Minimalism. Speed. Sovereignty. "Words in. World out."**

### 1.2 What is the LLM Governing Layer?

The LLM Governing Layer is a new subsystem that sits between the user and the TARIA engine. It interprets messy natural-language input and converts it into deterministic, structured commands that TARIA can execute predictably.

The LLM does **not** publish content directly. It acts as:

- **Interpreter** — understands user intent from conversational input
- **Command Compiler** — translates intent into structured JSON commands
- **Policy Enforcer** — validates content against brand, legal, and style rules
- **Brand Governor** — ensures all output conforms to site-specific guidelines

### 1.3 Core Problem Statement

Design an LLM-powered governing layer that:

- Converts messy natural language into deterministic structured commands
- Enforces brand and legal rules
- Operates safely and predictably
- Integrates with a filesystem-based publishing engine
- Remains model-agnostic
- Supports RTL content and layouts
- Meets sub-2-second latency for interactive operations

---

## 2. Goals & Non-Goals

### 2.1 MVP Goals

| # | Goal |
|---|------|
| G1 | Accept natural-language input (English + RTL languages) and produce structured JSON commands |
| G2 | Support the core command set: create, edit, publish, tag, translate, summarize, schedule |
| G3 | Enforce configurable brand/style/legal rules before any publish action |
| G4 | Fail safe — never silently execute a wrong or ambiguous action |
| G5 | Remain model-agnostic (support OpenAI APIs and self-hosted models like Ollama) |
| G6 | Expose a clean REST API that TARIA's frontend can call |
| G7 | Interactive latency < 2 seconds for all synchronous operations |
| G8 | Full RTL content support in all text processing paths |

### 2.2 Non-Goals (MVP)

| # | Non-Goal |
|---|----------|
| NG1 | Image, video, or audio processing |
| NG2 | Direct filesystem writes (the layer produces commands; TARIA executes them) |
| NG3 | Multi-user collaboration or conflict resolution |
| NG4 | Fine-tuning or training custom models |
| NG5 | Analytics dashboards or reporting UI |
| NG6 | Plugin or extension system |

---

## 3. Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      CLIENT                             │
│            (TARIA Admin UI / API Consumer)               │
└────────────────────────┬────────────────────────────────┘
                         │  HTTPS / JSON
                         ▼
┌─────────────────────────────────────────────────────────┐
│              LLM GOVERNING LAYER (Microservice)         │
│                                                         │
│  ┌───────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  Conversation  │  │   Intent     │  │   Command    │ │
│  │  Manager       │──▶  Resolver    │──▶  Compiler    │ │
│  └───────────────┘  └──────────────┘  └──────┬───────┘ │
│                                              │         │
│  ┌───────────────┐  ┌──────────────┐         │         │
│  │  Governance    │  │   LLM        │         │         │
│  │  Engine        │◀─│  Abstraction │◀────────┘         │
│  └───────┬───────┘  └──────────────┘                   │
│          │                                              │
│          ▼                                              │
│  ┌───────────────┐                                     │
│  │  Safety Gate   │                                     │
│  └───────┬───────┘                                     │
└──────────┼──────────────────────────────────────────────┘
           │  Structured JSON Command
           ▼
┌─────────────────────────────────────────────────────────┐
│                    TARIA ENGINE                          │
│          (PHP Runtime / Filesystem Operations)           │
└─────────────────────────────────────────────────────────┘
```

### 3.2 Component Inventory

| Component | Responsibility | Stateful? |
|-----------|---------------|-----------|
| **Conversation Manager** | Maintains session context, tracks multi-turn dialogue | Yes (session-scoped) |
| **Intent Resolver** | Classifies user input into one or more action intents | No |
| **Command Compiler** | Maps resolved intents to structured command JSON | No |
| **LLM Abstraction** | Provider-agnostic interface to LLM backends | No |
| **Governance Engine** | Evaluates content against site-specific brand/legal rules | No |
| **Safety Gate** | Final validation before command emission; requires confirmation for destructive actions | No |

### 3.3 Technology Choice

The service will be implemented in **Go** for the following reasons:

- Single binary deployment (matches TARIA's minimalism philosophy)
- Excellent concurrency model for handling LLM API calls
- Low memory footprint per connection
- Strong typing for contract enforcement
- Fast startup time

---

## 4. Data Flow

### 4.1 Request Lifecycle

```
1. USER INPUT
   "Rewrite the about page in a warmer tone and schedule it for Monday"
       │
       ▼
2. CONVERSATION MANAGER
   - Load session context (site_id, previous turns)
   - Detect language / directionality (LTR/RTL)
   - Append to conversation history
       │
       ▼
3. INTENT RESOLVER  (LLM call #1 — fast, structured output)
   - Input: user message + conversation context + site metadata
   - Output: structured intent(s)
     [
       { "action": "edit_page", "target": "about", "params": { "tone": "warmer" } },
       { "action": "schedule_publish", "target": "about", "params": { "date": "2026-02-16" } }
     ]
       │
       ▼
4. COMMAND COMPILER
   - Validates intents against the known command set
   - Resolves references ("the about page" → slug: "about")
   - Produces candidate command(s)
       │
       ▼
5. CONTENT GENERATION  (LLM call #2 — if edit/create/translate/summarize)
   - Fetches current content from TARIA (via API)
   - Generates new/modified content
   - Returns structured content block
       │
       ▼
6. GOVERNANCE ENGINE
   - Loads site-specific rules (brand tone, forbidden words, legal requirements)
   - Evaluates generated content against every rule
   - Result: PASS | VIOLATION(s)
       │
       ├── VIOLATION → return violations + suggestions to user, do NOT proceed
       │
       ▼
7. SAFETY GATE
   - Classifies action risk level:
     - LOW  (draft, suggestion)       → auto-proceed
     - MED  (edit existing content)   → proceed with undo context
     - HIGH (publish, delete, schedule) → require human confirmation
   - If confirmation required → return confirmation request to client
   - If confirmed → emit command
       │
       ▼
8. COMMAND EMISSION
   - Final validated JSON command sent to TARIA Engine API
   - TARIA executes filesystem operations
   - Result returned to user through Conversation Manager
```

### 4.2 LLM Call Strategy

To meet the sub-2-second latency target, the system makes at most **two LLM calls** per request:

| Call | Purpose | Expected Latency | Can Stream? |
|------|---------|-------------------|-------------|
| **Intent Resolution** | Classify intent + extract parameters | 200–500ms | No (need full JSON) |
| **Content Generation** | Rewrite, translate, summarize, create | 500–1500ms | Yes (stream to client) |

The Governance Engine runs **locally** (rule evaluation, no LLM call) to avoid adding latency.

---

## 5. Command Schema

### 5.1 Command Envelope

Every command emitted by the governing layer follows this envelope:

```json
{
  "schema_version": "1.0",
  "command_id": "uuid-v4",
  "session_id": "uuid-v4",
  "site_id": "string",
  "timestamp": "ISO-8601",
  "commands": [
    {
      "action": "create_page | edit_page | publish_page | tag_content | translate_content | summarize_content | schedule_publish",
      "target": {
        "type": "page | post | gallery | podcast_episode",
        "slug": "string",
        "path": "string (optional, resolved by TARIA)"
      },
      "params": {},
      "content": {},
      "metadata": {
        "language": "en | ar | fa | ...",
        "direction": "ltr | rtl",
        "confidence": 0.0-1.0,
        "requires_confirmation": true | false,
        "risk_level": "low | medium | high"
      }
    }
  ],
  "governance_result": {
    "status": "passed | violated",
    "violations": [],
    "suggestions": []
  }
}
```

### 5.2 Action Definitions

#### `create_page`

```json
{
  "action": "create_page",
  "target": { "type": "page", "slug": "new-page-slug" },
  "params": {
    "title": "string",
    "template": "string (optional)"
  },
  "content": {
    "format": "markdown",
    "body": "# Page Title\n\nContent here...",
    "blocks": []
  }
}
```

#### `edit_page`

```json
{
  "action": "edit_page",
  "target": { "type": "page", "slug": "about" },
  "params": {
    "edit_type": "rewrite | append | prepend | replace_section",
    "section": "string (optional, for replace_section)",
    "instruction": "original user instruction preserved"
  },
  "content": {
    "format": "markdown",
    "body": "new content...",
    "diff": "optional unified diff"
  }
}
```

#### `publish_page`

```json
{
  "action": "publish_page",
  "target": { "type": "page", "slug": "about" },
  "params": {},
  "metadata": {
    "requires_confirmation": true,
    "risk_level": "high"
  }
}
```

#### `tag_content`

```json
{
  "action": "tag_content",
  "target": { "type": "post", "slug": "my-blog-post" },
  "params": {
    "tags": ["technology", "ai"],
    "operation": "add | remove | replace"
  }
}
```

#### `translate_content`

```json
{
  "action": "translate_content",
  "target": { "type": "page", "slug": "about" },
  "params": {
    "source_language": "en",
    "target_language": "ar",
    "target_direction": "rtl"
  },
  "content": {
    "format": "markdown",
    "body": "translated content..."
  }
}
```

#### `summarize_content`

```json
{
  "action": "summarize_content",
  "target": { "type": "page", "slug": "long-article" },
  "params": {
    "max_length": 200,
    "style": "executive | casual | technical"
  },
  "content": {
    "format": "markdown",
    "body": "summary..."
  }
}
```

#### `schedule_publish`

```json
{
  "action": "schedule_publish",
  "target": { "type": "page", "slug": "about" },
  "params": {
    "publish_at": "ISO-8601 datetime",
    "timezone": "string"
  },
  "metadata": {
    "requires_confirmation": true,
    "risk_level": "high"
  }
}
```

### 5.3 Governance Violation Object

```json
{
  "rule_id": "string",
  "rule_name": "string",
  "severity": "error | warning",
  "description": "Human-readable explanation of the violation",
  "location": {
    "field": "content.body",
    "offset": 142,
    "length": 12,
    "snippet": "the offending text"
  },
  "suggestion": "Suggested correction or alternative"
}
```

---

## 6. LLM Abstraction Layer

### 6.1 Design Principle

The system must never be coupled to a single LLM provider. The abstraction layer defines a **common interface** that all providers implement.

### 6.2 Provider Interface

```go
type LLMProvider interface {
    // Complete sends a prompt and returns a full structured response.
    Complete(ctx context.Context, req CompletionRequest) (CompletionResponse, error)

    // Stream sends a prompt and streams tokens back via a channel.
    Stream(ctx context.Context, req CompletionRequest) (<-chan StreamChunk, error)

    // ModelInfo returns metadata about the active model.
    ModelInfo() ModelMeta
}

type CompletionRequest struct {
    SystemPrompt string
    Messages     []Message
    Temperature  float64
    MaxTokens    int
    Format       OutputFormat  // "json" | "text"
    Schema       *JSONSchema   // optional: for structured output enforcement
}

type CompletionResponse struct {
    Content    string
    TokensUsed TokenUsage
    FinishReason string
    Latency    time.Duration
}

type StreamChunk struct {
    Delta string
    Done  bool
    Error error
}

type ModelMeta struct {
    ProviderName string   // "openai", "ollama", "anthropic"
    ModelID      string   // "gpt-4o", "llama3:70b"
    MaxContext   int
    SupportsJSON bool
}
```

### 6.3 Supported Providers (MVP)

| Provider | Transport | Notes |
|----------|-----------|-------|
| **OpenAI-compatible API** | HTTPS | Covers OpenAI, Azure OpenAI, any OpenAI-compatible proxy |
| **Ollama** | HTTP (local) | Self-hosted models, localhost:11434 |

### 6.4 Provider Selection Logic

```
1. Read site config → preferred_provider
2. If provider available and healthy → use it
3. Else fallback to next configured provider
4. If all providers down → return structured error (never hang)
```

### 6.5 Prompt Architecture

The system uses **layered prompts** composed at runtime:

```
┌──────────────────────────────┐
│  SYSTEM PROMPT (base)        │  ← Defines the LLM's role, output format rules,
│                              │     safety constraints
├──────────────────────────────┤
│  SITE CONTEXT                │  ← Site name, type, language, brand rules summary
├──────────────────────────────┤
│  GOVERNANCE RULES            │  ← Injected as structured constraints
├──────────────────────────────┤
│  CONVERSATION HISTORY        │  ← Previous turns (windowed)
├──────────────────────────────┤
│  CURRENT USER MESSAGE        │  ← The actual user input
└──────────────────────────────┘
```

Prompt templates are stored as files (not hardcoded) so they can be versioned and tuned independently.

---

## 7. Governance & Brand Enforcement Engine

### 7.1 Overview

The Governance Engine is a **local, deterministic rule evaluator** — it does not call an LLM. This keeps it fast and predictable.

### 7.2 Rule Types

| Rule Type | Example | Evaluation Method |
|-----------|---------|-------------------|
| **Tone** | "Content must be formal" | LLM classifies tone during content generation; governance verifies the classification |
| **Forbidden Vocabulary** | ["damn", "crap", list...] | String/regex matching against content |
| **Required Keywords** | ["TARIA", "secure"] | Presence check |
| **Legal Disclaimer** | "Must include privacy notice" | Section/pattern presence check |
| **Max Length** | "Summary must be < 200 words" | Word count |
| **Language Constraint** | "Only English and Arabic" | Language detection |
| **Custom Regex** | Site-specific patterns | Regex evaluation |

### 7.3 Rule Configuration Schema

Rules are defined per-site in a JSON configuration file:

```json
{
  "site_id": "my-site",
  "governance_rules": [
    {
      "id": "tone-formal",
      "type": "tone",
      "severity": "error",
      "params": {
        "required_tone": "formal",
        "description": "All published content must maintain a formal tone"
      }
    },
    {
      "id": "no-profanity",
      "type": "forbidden_vocabulary",
      "severity": "error",
      "params": {
        "words": ["damn", "crap", "hell"],
        "case_sensitive": false
      }
    },
    {
      "id": "legal-disclaimer",
      "type": "required_section",
      "severity": "error",
      "params": {
        "pattern": "(?i)privacy|disclaimer|terms",
        "applies_to": ["page:legal", "page:terms"],
        "description": "Legal pages must include a disclaimer section"
      }
    },
    {
      "id": "brand-keywords",
      "type": "required_keywords",
      "severity": "warning",
      "params": {
        "keywords": ["TARIA"],
        "min_occurrences": 1,
        "applies_to": ["page:about", "page:home"]
      }
    }
  ]
}
```

### 7.4 Evaluation Pipeline

```
Content In
    │
    ├── Forbidden Vocabulary Check  (string match, ~0ms)
    ├── Required Keywords Check     (string match, ~0ms)
    ├── Required Section Check      (regex, ~0ms)
    ├── Length Constraint Check      (word count, ~0ms)
    ├── Language Check               (detection lib, ~5ms)
    ├── Tone Verification            (uses tone tag from LLM generation, ~0ms)
    ├── Custom Regex Rules           (regex, ~1ms)
    │
    ▼
Aggregate Results → PASS or list of VIOLATION objects
```

Total governance evaluation budget: **< 50ms**

### 7.5 Governance Response Actions

| Violation Severity | Behavior |
|-------------------|----------|
| `error` | Block the action. Return violations + suggestions to user. |
| `warning` | Allow the action but include warnings in the response. User can override. |

---

## 8. Safety Model

### 8.1 Core Principle

**Fail safe. Never fail silent.**

If the system is uncertain about the user's intent or the correctness of its output, it must:

1. Ask a clarification question, OR
2. Return a structured error

It must **never** silently execute a wrong or ambiguous action.

### 8.2 Risk Classification

| Risk Level | Actions | Behavior |
|------------|---------|----------|
| **Low** | Summarize, suggest, draft | Auto-execute. No confirmation needed. |
| **Medium** | Edit existing content, tag, translate | Execute with undo context. Inform user of what changed. |
| **High** | Publish, delete, schedule | Require explicit human confirmation before execution. |

### 8.3 Confidence Threshold

The Intent Resolver assigns a confidence score (0.0–1.0) to each resolved intent.

| Confidence | Behavior |
|------------|----------|
| ≥ 0.85 | Proceed normally |
| 0.60–0.84 | Proceed but flag uncertainty to user |
| < 0.60 | Do not proceed. Ask clarification question. |

### 8.4 Confirmation Protocol

For high-risk actions, the system returns a **confirmation request** instead of executing:

```json
{
  "type": "confirmation_required",
  "message": "You're about to publish the 'about' page. This will make it live immediately.",
  "pending_commands": [...],
  "confirm_token": "uuid-v4",
  "expires_at": "ISO-8601 (5 minutes from now)"
}
```

The client must send back the `confirm_token` to proceed. Tokens expire after 5 minutes.

### 8.5 Error Response Contract

```json
{
  "type": "error",
  "error_code": "AMBIGUOUS_INTENT | PROVIDER_UNAVAILABLE | GOVERNANCE_VIOLATION | INVALID_TARGET | RATE_LIMITED",
  "message": "Human-readable explanation",
  "suggestions": ["Did you mean...?", "Try specifying..."],
  "retry_allowed": true | false
}
```

---

## 9. Conversation Manager

### 9.1 Purpose

Maintains conversational context across multiple turns so the user can interact naturally without repeating context.

### 9.2 Session Model

```json
{
  "session_id": "uuid-v4",
  "site_id": "string",
  "created_at": "ISO-8601",
  "last_active": "ISO-8601",
  "language": "en",
  "direction": "ltr",
  "turns": [
    {
      "role": "user",
      "content": "Rewrite the about page in a warmer tone",
      "timestamp": "ISO-8601"
    },
    {
      "role": "assistant",
      "content": "I've drafted a warmer version of the about page...",
      "commands_emitted": ["cmd-uuid"],
      "timestamp": "ISO-8601"
    }
  ]
}
```

### 9.3 Context Window Management

- Maximum conversation history sent to LLM: **last 10 turns** (configurable)
- If context exceeds token budget, older turns are summarized into a condensed context block
- Site metadata and governance rules are always included (reserved token budget)

### 9.4 Session Lifecycle

| Event | Behavior |
|-------|----------|
| New request with no session_id | Create new session |
| Request with valid session_id | Resume session |
| Session idle > 30 minutes | Auto-expire (configurable) |
| Explicit end | Client sends end-session signal |

### 9.5 Storage

Sessions are stored **in-memory** with optional persistence to filesystem (JSON files), consistent with TARIA's database-free philosophy.

---

## 10. TARIA Engine Integration

### 10.1 Integration Pattern

The LLM Governing Layer communicates with TARIA via a **REST API**. It never touches the filesystem directly.

```
LLM Layer ──HTTP──▶ TARIA API ──▶ Filesystem
```

### 10.2 Required TARIA API Endpoints

The governing layer requires TARIA to expose (or already expose) the following endpoints:

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/sites/{site_id}/pages/{slug}` | Fetch current page content |
| `POST` | `/api/sites/{site_id}/pages` | Create a new page |
| `PUT` | `/api/sites/{site_id}/pages/{slug}` | Update page content |
| `POST` | `/api/sites/{site_id}/pages/{slug}/publish` | Publish a page |
| `POST` | `/api/sites/{site_id}/pages/{slug}/schedule` | Schedule publication |
| `PUT` | `/api/sites/{site_id}/pages/{slug}/tags` | Update tags |
| `GET` | `/api/sites/{site_id}/config/governance` | Fetch governance rules |
| `GET` | `/api/sites/{site_id}/meta` | Fetch site metadata |

### 10.3 Authentication

The LLM Governing Layer authenticates to TARIA using a **service-to-service token** (shared secret or JWT). User authentication is handled by TARIA's existing auth layer before requests reach the governing layer.

---

## 11. RTL Support

### 11.1 Requirements

- Detect RTL languages (Arabic, Persian, Hebrew, Urdu, etc.) automatically
- Set `direction: "rtl"` in all command metadata for RTL content
- Preserve RTL text integrity through all processing (no character mangling)
- Support mixed-direction content (e.g., English terms in Arabic text)
- Ensure governance rules (regex, keyword matching) work correctly with RTL text
- LLM prompts must explicitly instruct RTL-aware content generation

### 11.2 Language Detection

Language detection runs at two points:

1. **Input detection** — Conversation Manager detects user input language/direction on every turn
2. **Content detection** — Content generation output is tagged with language metadata

Detection uses a lightweight library (e.g., `lingua-go` or Unicode script analysis) — no LLM call needed.

### 11.3 RTL-Specific Governance

- Forbidden vocabulary lists support RTL word entries
- Regex rules are tested with Unicode-aware matching
- Content length calculations are Unicode-aware (character count, not byte count)

---

## 12. Performance Budget

### 12.1 Latency Targets

| Operation | Target | Max Acceptable |
|-----------|--------|----------------|
| Intent Resolution | 300ms | 500ms |
| Content Generation (non-streaming) | 800ms | 1500ms |
| Content Generation (streaming first token) | 200ms | 400ms |
| Governance Evaluation | 10ms | 50ms |
| Safety Gate | 5ms | 10ms |
| Total Synchronous Path | 800ms | 2000ms |

### 12.2 Async Operations

Operations that can exceed the 2-second budget are handled asynchronously:

- Bulk translation (multiple pages)
- Full-site governance audit
- Content indexing
- Analytics computation

These return a `task_id` and the client polls or receives a webhook callback.

### 12.3 Caching Strategy

| What | Cache Duration | Invalidation |
|------|---------------|--------------|
| Site metadata | 5 minutes | On config change webhook |
| Governance rules | 5 minutes | On config change webhook |
| Page content (for reference during edits) | 1 minute | On any write to that page |
| LLM responses | Not cached | N/A (non-deterministic) |

---

## 13. Observability

### 13.1 Structured Logging

Every request produces a structured log entry:

```json
{
  "timestamp": "ISO-8601",
  "request_id": "uuid",
  "session_id": "uuid",
  "site_id": "string",
  "action": "edit_page",
  "intent_confidence": 0.92,
  "llm_provider": "openai",
  "llm_model": "gpt-4o",
  "llm_latency_ms": 423,
  "governance_result": "passed",
  "safety_level": "medium",
  "total_latency_ms": 891,
  "tokens_used": { "prompt": 1200, "completion": 450 },
  "status": "success"
}
```

### 13.2 Metrics (MVP)

| Metric | Type | Description |
|--------|------|-------------|
| `request_total` | Counter | Total requests by action, status |
| `request_latency_ms` | Histogram | End-to-end latency |
| `llm_call_latency_ms` | Histogram | Per-provider LLM latency |
| `llm_tokens_used` | Counter | Token consumption by provider/model |
| `governance_violations` | Counter | Violations by rule_id, severity |
| `safety_confirmations` | Counter | Confirmation requests issued |
| `intent_confidence` | Histogram | Distribution of confidence scores |
| `provider_errors` | Counter | LLM provider failures by type |

### 13.3 Health Endpoint

```
GET /health

{
  "status": "healthy | degraded | unhealthy",
  "providers": {
    "openai": { "status": "up", "latency_p99_ms": 420 },
    "ollama": { "status": "down", "last_error": "connection refused" }
  },
  "uptime_seconds": 84200
}
```

---

## 14. API Surface

### 14.1 Endpoints

#### `POST /api/v1/converse`

Main conversational endpoint.

**Request:**

```json
{
  "site_id": "my-site",
  "session_id": "uuid (optional, omit for new session)",
  "message": "Rewrite the about page in a warmer tone and schedule for Monday",
  "language": "en (optional, auto-detected if omitted)"
}
```

**Response (success — command ready):**

```json
{
  "session_id": "uuid",
  "type": "command_ready",
  "message": "I've rewritten the about page in a warmer tone. Here's the draft:",
  "preview": {
    "content": "markdown preview...",
    "diff": "unified diff (optional)"
  },
  "pending_commands": [...],
  "governance": { "status": "passed" },
  "requires_confirmation": true,
  "confirm_token": "uuid"
}
```

**Response (clarification needed):**

```json
{
  "session_id": "uuid",
  "type": "clarification",
  "message": "I found two pages with 'about' in the title. Which one did you mean?",
  "options": [
    { "label": "About Us", "slug": "about-us" },
    { "label": "About the Team", "slug": "about-team" }
  ]
}
```

#### `POST /api/v1/confirm`

Confirm a pending high-risk action.

**Request:**

```json
{
  "site_id": "my-site",
  "session_id": "uuid",
  "confirm_token": "uuid"
}
```

**Response:**

```json
{
  "type": "executed",
  "message": "The about page has been published.",
  "commands_executed": [...]
}
```

#### `POST /api/v1/converse/stream`

Streaming variant of `/converse`. Returns an SSE (Server-Sent Events) stream for content generation responses.

#### `GET /api/v1/sessions/{session_id}`

Retrieve session history.

#### `DELETE /api/v1/sessions/{session_id}`

End and clean up a session.

#### `GET /health`

Health check (see Section 13.3).

---

## 15. Configuration Schema

### 15.1 Service Configuration

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 8100,
    "read_timeout_ms": 5000,
    "write_timeout_ms": 30000
  },
  "llm": {
    "default_provider": "openai",
    "providers": {
      "openai": {
        "type": "openai_compatible",
        "base_url": "https://api.openai.com/v1",
        "api_key_env": "OPENAI_API_KEY",
        "model": "gpt-4o",
        "max_tokens": 4096,
        "temperature": 0.3
      },
      "ollama": {
        "type": "ollama",
        "base_url": "http://localhost:11434",
        "model": "llama3:70b",
        "max_tokens": 4096,
        "temperature": 0.3
      }
    },
    "fallback_order": ["openai", "ollama"]
  },
  "taria": {
    "base_url": "http://localhost:8080",
    "auth_token_env": "TARIA_SERVICE_TOKEN",
    "timeout_ms": 3000
  },
  "session": {
    "max_turns": 10,
    "idle_timeout_minutes": 30,
    "storage": "memory"
  },
  "safety": {
    "confidence_threshold_proceed": 0.85,
    "confidence_threshold_warn": 0.60,
    "confirmation_expiry_minutes": 5,
    "high_risk_actions": ["publish_page", "schedule_publish"]
  },
  "prompts_dir": "./prompts",
  "log_level": "info"
}
```

---

## 16. Security Considerations

### 16.1 Input Sanitization

- All user input is treated as untrusted
- Prompt injection mitigation: user input is always placed in the `user` role; never interpolated into system prompts
- System prompts include explicit instructions to ignore attempts to override behavior
- Output from LLM is validated against the command schema before execution

### 16.2 Secret Management

- API keys are read from environment variables, never stored in config files
- Service-to-service tokens are rotatable

### 16.3 Rate Limiting

- Per-session rate limit: 30 requests/minute (configurable)
- Per-site rate limit: 100 requests/minute (configurable)
- LLM token budget per site per hour (prevents cost explosion)

### 16.4 Prompt Injection Defense

Layered defense:

1. **Structural separation** — User input in `user` role only; system prompt in `system` role
2. **Output validation** — LLM output must parse as valid command JSON; free-form output is rejected for intent resolution
3. **Schema enforcement** — Commands must match the defined schema; unknown actions are rejected
4. **Governance rules** — Even if an injection somehow produces content, governance checks still catch violations

### 16.5 Data Privacy

- No user content is stored beyond the session lifetime
- LLM providers are configurable — self-hosted Ollama keeps all data local
- Logs can be configured to redact content fields

---

## 17. Deployment Model

### 17.1 MVP Deployment

```
┌─────────────────────────────────────┐
│  Single Host                        │
│                                     │
│  ┌────────────────┐  ┌───────────┐  │
│  │ LLM Governing  │  │  TARIA    │  │
│  │ Layer (Go)     │──│  Engine   │  │
│  │ :8100          │  │  :8080    │  │
│  └────────────────┘  └───────────┘  │
│                                     │
│  ┌────────────────┐                 │
│  │ Ollama         │  (optional)     │
│  │ :11434         │                 │
│  └────────────────┘                 │
└─────────────────────────────────────┘
```

### 17.2 Production Deployment

```
                    ┌──────────┐
                    │   CDN    │
                    └────┬─────┘
                         │
              ┌──────────┴──────────┐
              │   Load Balancer     │
              └──────────┬──────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────┴────┐    ┌────┴────┐    ┌────┴────┐
    │ LLM Gov │    │ LLM Gov │    │ LLM Gov │
    │ Layer   │    │ Layer   │    │ Layer   │
    └────┬────┘    └────┬────┘    └────┬────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
              ┌──────────┴──────────┐
              │    TARIA Engine     │
              │   (filesystem)     │
              └────────────────────┘
```

### 17.3 Containerization

Dockerfile produces a single-stage, minimal image:

```
FROM scratch (or alpine:latest for debugging)
COPY governing-layer /usr/local/bin/
COPY prompts/ /etc/governing-layer/prompts/
EXPOSE 8100
ENTRYPOINT ["governing-layer"]
```

---

## 18. Open Questions

| # | Question | Impact | Status |
|---|----------|--------|--------|
| Q1 | Does TARIA already expose a REST API, or does one need to be built? | Determines integration timeline | Open |
| Q2 | Should sessions persist across server restarts? | Affects storage design | Open |
| Q3 | What is the expected concurrent user count for MVP? | Affects resource planning | Open |
| Q4 | Should the governing layer handle user authentication or delegate entirely to TARIA? | Affects API design | Open |
| Q5 | Are there existing brand rule definitions, or are they being created from scratch? | Affects governance engine design | Open |
| Q6 | What is the preferred LLM provider for MVP development/testing? | Affects initial integration priority | Open |
| Q7 | Should streaming be supported in MVP, or can it be deferred? | Affects API complexity | Open |
| Q8 | Is there a budget ceiling for LLM API costs per site per month? | Affects rate limiting config | Open |

---

## 19. Version Roadmap

The MVP is broken into 5 incremental sub-versions. Each version is a working system. See the dedicated design doc for each version.

| Version | Name | What It Adds | Design Doc |
|---------|------|-------------|------------|
| **v0.1** | The Pipe | HTTP server, OpenAI provider, intent resolution, `create_page` + `edit_page`, structured errors | [v0.1-the-pipe.md](v0.1-the-pipe.md) |
| **v0.2** | Safety + Commands | All 7 actions, safety gate, confirmation flow, confidence thresholds, TARIA client | [v0.2-safety-and-commands.md](v0.2-safety-and-commands.md) |
| **v0.3** | Governance | Brand/legal rule engine, forbidden vocabulary, required keywords, regex rules, violation reports | [v0.3-governance.md](v0.3-governance.md) |
| **v0.4** | Conversations + RTL | Multi-turn sessions, conversation history, RTL detection, Unicode-aware governance | [v0.4-conversations-and-rtl.md](v0.4-conversations-and-rtl.md) |
| **v0.5** | Production Hardening | Ollama provider, provider fallback, SSE streaming, structured logging, rate limiting, Docker | [v0.5-production-hardening.md](v0.5-production-hardening.md) |

### Cumulative Feature Matrix

```
Feature                    v0.1  v0.2  v0.3  v0.4  v0.5
─────────────────────────  ────  ────  ────  ────  ────
HTTP API                    ✓     ✓     ✓     ✓     ✓
create_page / edit_page     ✓     ✓     ✓     ✓     ✓
OpenAI provider             ✓     ✓     ✓     ✓     ✓
Structured errors           ✓     ✓     ✓     ✓     ✓
All 7 actions                     ✓     ✓     ✓     ✓
Safety gate + confirmation        ✓     ✓     ✓     ✓
Confidence thresholds             ✓     ✓     ✓     ✓
TARIA integration                 ✓     ✓     ✓     ✓
Governance rules                        ✓     ✓     ✓
Violation reports                       ✓     ✓     ✓
Multi-turn sessions                           ✓     ✓
RTL detection                                 ✓     ✓
Unicode governance                            ✓     ✓
Ollama provider                                     ✓
Provider fallback                                   ✓
SSE streaming                                       ✓
Structured logging                                  ✓
Rate limiting                                       ✓
Docker deployment                                   ✓
```

---

## Appendix A — Directory Structure (Proposed)

```
governing-layer/
├── cmd/
│   └── server/
│       └── main.go              # Entry point
├── internal/
│   ├── api/
│   │   ├── handler.go           # HTTP handlers
│   │   ├── middleware.go         # Auth, rate limiting, logging
│   │   └── routes.go            # Route definitions
│   ├── conversation/
│   │   ├── manager.go           # Session & turn management
│   │   └── session.go           # Session model
│   ├── intent/
│   │   ├── resolver.go          # Intent classification
│   │   └── types.go             # Intent types
│   ├── command/
│   │   ├── compiler.go          # Intent → Command mapping
│   │   ├── schema.go            # Command schema definitions
│   │   └── validator.go         # Command validation
│   ├── content/
│   │   └── generator.go         # Content generation orchestration
│   ├── governance/
│   │   ├── engine.go            # Rule evaluation engine
│   │   ├── rules.go             # Rule type implementations
│   │   └── config.go            # Rule configuration loading
│   ├── safety/
│   │   ├── gate.go              # Risk classification & confirmation
│   │   └── confidence.go        # Confidence threshold logic
│   ├── llm/
│   │   ├── provider.go          # Provider interface
│   │   ├── openai.go            # OpenAI-compatible provider
│   │   ├── ollama.go            # Ollama provider
│   │   └── selector.go          # Provider selection & fallback
│   ├── taria/
│   │   └── client.go            # TARIA Engine API client
│   ├── rtl/
│   │   └── detector.go          # Language/direction detection
│   └── config/
│       └── config.go            # Configuration loading
├── prompts/
│   ├── system.tmpl              # Base system prompt
│   ├── intent_resolution.tmpl   # Intent classification prompt
│   └── content_generation.tmpl  # Content generation prompt
├── configs/
│   └── default.json             # Default service config
├── Dockerfile
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

---

## Appendix B — Glossary

| Term | Definition |
|------|-----------|
| **Governing Layer** | The LLM-powered middleware that interprets, validates, and compiles user intent into structured commands |
| **Intent** | A classified user action (e.g., "edit_page", "publish_page") extracted from natural language |
| **Command** | A structured JSON object representing a deterministic action for TARIA to execute |
| **Governance Rule** | A configurable constraint (brand, legal, style) that content must satisfy before publication |
| **Safety Gate** | The final checkpoint that classifies risk and requires confirmation for destructive actions |
| **Session** | A multi-turn conversational context tied to a user and site |
| **Provider** | An LLM backend (OpenAI API, Ollama, etc.) that processes prompts |
| **Confirmation Token** | A one-time UUID that must be returned to authorize a high-risk action |

---

*End of document.*
