---
title: "SourceMind — AI Code Understanding"
project: "AI Code Understanding / Repo Visualizer & Explainer"
team: "ByteHub"
lead: "Nellai Abiram"
event: "AI for Bharat Hackathon"
source: "SourceMind.pdf (uploaded)"
version: "1.0.0"
status: "Draft"
created: "2026-02-15"
---

# SourceMind — AI-Powered Code Understanding Platform

## Executive Summary

SourceMind is an AI-powered solution that transforms complex codebases into interactive visual architectures with contextual explanations. It addresses the critical problem of developers and students spending excessive time understanding unfamiliar codebases due to poor documentation, missing context, and lack of visual explanations.

## Problem Statement

Developers and students spend excessive time understanding unfamiliar codebases due to:
- Poor or outdated documentation
- Missing context about component interactions
- Lack of visual explanations for architecture and data flow
- Steep learning curves for beginners and open-source contributors

This slows learning, onboarding, collaboration, and contribution—especially for beginners and open-source contributors.

## Solution Overview

SourceMind solves the core problem of codebase complexity by:
- Converting complex codebases into clear visual architectures
- Explaining component interactions, data flow, and execution flow
- Providing LLM-backed natural-language Q&A over code with source snippets and line references
- Reducing time spent understanding new projects
- Helping beginners learn faster using visual + contextual explanations
- Improving onboarding and collaboration within development teams

### Unique Value Proposition

This solution eliminates dependence on outdated documentation, reduces learning and onboarding time, and makes code understanding accessible, affordable, and privacy-friendly for students, developers, and teams.

## Goals & Success Metrics

### Measurable Objectives

1. **Time Efficiency**: Reduce median time-to-answer for repo questions by 50% (baseline to be measured in MVP)
2. **Contributor Success**: Increase first-time-contributor success rate by +30%
3. **Performance**: Diagram generation time for repos <1k files: target < 20s (demo acceptable < 60s)
4. **Answer Quality**: QA correctness ≥ 75% grounded answers with sources present; hallucination rate < 10%

## Target Personas

### 1. Student / Beginner Developer
- **Pain Points**: Overwhelmed by large codebases, unclear where to start, lack of visual learning aids
- **Success Criteria**: Can understand repo structure in <10 minutes, ask questions in natural language, see visual architecture

### 2. New Hire / Onboarding Developer
- **Pain Points**: Slow onboarding, outdated docs, unclear component relationships
- **Success Criteria**: Productive contribution within first week, self-service learning, reduced mentor dependency

### 3. Open-Source Contributor / Maintainer
- **Pain Points**: High barrier to entry for contributors, repetitive explanation requests
- **Success Criteria**: Faster PR reviews, more confident contributors, reduced maintainer burden

## Scope

### MVP Features (Must-Have)

1. **Repository Ingestion**
   - Public GitHub repo ingestion via URL
   - Optional branch selection
   - Optional private token for private repos
   - Privacy-by-default (ephemeral storage; explicit opt-in to persist)

2. **Code Analysis Pipeline**
   - Repo parser & language detector
   - Semantic chunking with overlap
   - Embedding generation
   - FAISS vector store for semantic search

3. **Visual Architecture Generation**
   - Automatic interactive architecture diagram (mermaid.js)
   - Downloadable PNG/SVG export
   - Component dependency mapping

4. **AI-Powered Q&A**
   - LLM-backed question answering
   - Grounded answers with source snippets
   - File path and line number references
   - Confidence scoring

5. **Web Interface**
   - Repo ingest page with job status
   - Interactive diagram explorer
   - Code viewer with syntax highlighting
   - Q&A chat interface

### Post-MVP / Stretch Features (Nice-to-Have)

- Multi-language deep code analysis
- Code snippet extraction & refactoring hints
- Shareable snapshots with comments
- Team workspaces and collaboration
- On-premise / private cloud deployment option
- Custom diagram styling and annotations
- Integration with IDEs and CI/CD pipelines

## High-Level Architecture

```mermaid
graph TB
    A[User] -->|Submit Repo URL| B[Ingest API]
    B -->|Clone & Isolate| C[Git Service]
    C -->|Files| D[Parser & Chunker]
    D -->|Chunks| E[Embeddings Generator]
    E -->|Vectors| F[Vector DB - FAISS]
    D -->|AST & Dependencies| G[Diagram Generator]
    G -->|Mermaid| H[Frontend]
    F -->|Context Retrieval| I[Analysis Service - LLM]
    I -->|Answers + Sources| H
    J[Cache Layer - Redis] -.->|repo+commit_hash| B
    K[PostgreSQL] -->|Metadata| H
    L[Secrets Manager] -.->|Tokens| B
```

### Architecture Components

**Frontend Layer**
- React + Tailwind CSS
- Interactive diagram rendering (mermaid.js)
- Code viewer with syntax highlighting
- Real-time job status updates

**API Layer**
- Node.js + Express/Fastify + TypeScript
- RESTful endpoints for ingest, query, diagram
- JWT authentication + role-based access
- Rate limiting and request validation

**Processing Layer**
- Git clone service (isolated containers)
- Tree-sitter based parser (multi-language)
- Custom semantic chunker with overlap
- Dependency analyzer for diagram generation

**AI/ML Layer**
- Embedding service (OpenAI/Anthropic/local model)
- Vector database (FAISS or Pinecone)
- LLM service with provider adapters (AWS Bedrock/OpenAI/local)
- Retrieval-augmented generation (RAG) pipeline

**Data Layer**
- PostgreSQL for metadata (repos, jobs, users)
- Redis for caching and job queues
- S3-compatible object store for temporary files
- FAISS for vector embeddings

**Security & Privacy**
- Secrets redaction before LLM processing
- Ephemeral storage by default (24-hour retention)
- Opt-in persistence with user consent
- Encrypted token storage

## Process Flow

### End-to-End User Journey

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Ingest API
    participant G as Git Service
    participant P as Parser
    participant E as Embeddings
    participant V as Vector DB
    participant D as Diagram Gen
    participant L as LLM Service

    U->>F: Submit repo URL + options
    F->>A: POST /api/repos/ingest
    A->>G: Clone repository
    G->>P: Parse files & detect languages
    P->>E: Generate chunks with overlap
    E->>V: Store embeddings + metadata
    P->>D: Analyze dependencies
    D->>F: Return mermaid diagram
    F->>U: Display diagram + file tree
    U->>F: Ask question
    F->>V: Semantic search for context
    V->>L: Retrieve top-k chunks
    L->>F: Answer + source snippets
    F->>U: Display answer with file/line refs
```

### Detailed Steps

1. **User submits repo URL** (public or with private token)
2. **System clones and creates manifest** (file list, language summary, commit hash)
3. **Parser detects languages** & splits files into chunks with overlap
4. **Batch embedding generation** and upsert to vector store with chunk metadata
5. **Generate architecture diagram** from module dependencies & imports (mermaid format)
6. **UI displays diagram** and interactive file tree
7. **User asks a question**:
   - Client sends question → embed query
   - Semantic search retrieves top-k relevant chunks
   - LLM prompt with retrieved contexts + instruction to quote sources
   - Show answer + file/line snippets with confidence score
8. **Optionally persist analysis** only if user opts in (privacy by default)

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React + Tailwind CSS | UI components and styling |
| **Backend** | Node.js + Express/Fastify + TypeScript | API server and business logic |
| **Parsing** | tree-sitter + custom chunker | Multi-language code parsing |
| **Embeddings** | OpenAI / Anthropic / local model | Text-to-vector conversion |
| **Vector DB** | FAISS (self-hosted) or Pinecone | Semantic search and retrieval |
| **LLM** | AWS Bedrock / OpenAI / local LLM | Question answering and analysis |
| **Database** | PostgreSQL | Metadata and user data |
| **Cache** | Redis | Job queues and caching |
| **Storage** | S3-compatible object store | Temporary file storage |
| **Auth** | JWT + role-based access | Authentication and authorization |
| **Diagram** | mermaid.js | Interactive diagram rendering |
| **DevOps** | Docker + GitHub Actions | CI/CD and containerization |
| **Orchestration** | Kubernetes + Helm (optional) | Production deployment |
| **Monitoring** | Prometheus + Grafana | Metrics and observability |
| **Security** | Secrets manager + encryption | Token and credential management |

## API Endpoints

### Repository Ingestion
```
POST /api/repos/ingest
Body: { url: string, branch?: string, private_token?: string, retain?: boolean }
Response: 202 { job_id: string }
```

### Job Status
```
GET /api/repos/{job_id}/status
Response: 200 { state: string, progress: number, repo_id?: string, error?: string }
```

### Diagram Retrieval
```
GET /api/repos/{repo_id}/diagram
Response: 200 { mermaid: string, metadata: object }
```

### Code Query
```
POST /api/query
Body: { repo_id: string, question: string }
Response: 200 { answer: string, confidence: number, sources: Array<{file, start_line, end_line, snippet}> }
```

## Data Models

### Repo
```typescript
{
  id: string (UUID)
  url: string
  commit_hash: string
  branch: string
  language_summary: object
  file_count: number
  created_at: timestamp
  retained_until: timestamp
  user_id: string
}
```

### Chunk
```typescript
{
  id: string (UUID)
  repo_id: string (FK)
  file_path: string
  start_line: number
  end_line: number
  text_hash: string
  size_bytes: number
  embedding_id: string
  language: string
  created_at: timestamp
}
```

### VectorEntry
```typescript
{
  vector_id: string
  chunk_id: string (FK)
  score: float
  created_at: timestamp
}
```

## Non-Functional Requirements

### Performance
- Diagram generation for repos <500 files: <30s
- Query response time: <3s (p95)
- Concurrent user support: 100+ simultaneous users
- Embedding batch processing: 1000 chunks/minute

### Scalability
- Horizontal scaling for API and processing services
- Queue-based job processing for large repos
- Caching strategy keyed by repo+commit_hash

### Security
- Secrets redaction before LLM processing
- Encrypted storage for private tokens
- Rate limiting per user/IP
- Input validation and sanitization

### Privacy
- Default ephemeral retention (24 hours)
- Explicit opt-in for persistence
- No data sharing with third parties
- User data deletion on request

### Reliability
- 99% uptime target for demo
- Graceful degradation on service failures
- Job retry mechanism with exponential backoff
- Error logging and alerting

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| LLM hallucinations | High | Strict retrieval-first prompts, source quoting requirement, confidence scoring |
| Large repo cost/time | Medium | Chunking policy, sample analysis, queue & rate limits, file filtering |
| Sensitive code leakage | High | Redact secrets, default ephemeral retention, opt-in persistence, no external sharing |
| API rate limits | Medium | Caching, batch processing, fallback providers |
| Parsing errors | Low | Multi-parser fallback, error handling, partial results |
| Vector DB performance | Medium | Index optimization, sharding, query optimization |

## Acceptance Criteria

### AC-001: Repository Ingestion
- **Given** a valid public GitHub repo URL
- **When** user submits for ingestion
- **Then** job completes successfully, manifest.json is created, file count matches actual

### AC-002: Diagram Generation
- **Given** a successfully ingested repo
- **When** diagram endpoint is called
- **Then** returns valid mermaid markdown that renders without errors

### AC-003: Q&A with Sources
- **Given** a question about the ingested repo
- **When** query is submitted
- **Then** returns answer with ≥1 source snippet and correct file/line mapping

### AC-004: Privacy Default
- **Given** a new repo ingestion without retain flag
- **When** checking retention policy
- **Then** default retention is set to ephemeral (24 hours)

### AC-005: Performance Benchmark
- **Given** a sample repo with <500 files
- **When** diagram generation is triggered
- **Then** completes in <30 seconds

## Milestones & Timeline

### Day 1: Foundation
- [ ] Set up project structure and Docker environment
- [ ] Implement ingest API endpoint
- [ ] Build Git clone service with isolation
- [ ] Create basic parser with tree-sitter
- [ ] Develop basic UI (ingest page + job status)

### Day 2: AI Pipeline
- [ ] Implement chunking strategy with overlap
- [ ] Build embedding pipeline
- [ ] Set up FAISS vector store
- [ ] Create semantic search service
- [ ] Implement basic Q&A with LLM integration

### Day 3: Visualization & Polish
- [ ] Build diagram generator from dependencies
- [ ] Implement mermaid export and rendering
- [ ] Create interactive file tree explorer
- [ ] Integrate code viewer with syntax highlighting
- [ ] Polish UI/UX and add loading states

### Day 4: Testing & Demo
- [ ] Run acceptance tests (AC-001 through AC-005)
- [ ] Performance testing and optimization
- [ ] Create demo video and presentation
- [ ] Prepare submission artifacts
- [ ] Final bug fixes and documentation

## Testing Strategy

### Unit Tests
- Parser output validation
- Chunking algorithm correctness
- Embedding generation
- API endpoint responses

### Integration Tests
- End-to-end ingestion flow
- Q&A with mock LLM responses
- Diagram generation pipeline
- Cache invalidation

### E2E Demo Test
- Ingest sample public repo (e.g., express.js)
- Verify diagram renders correctly
- Ask 5 test questions and validate sources
- Check privacy settings applied

## TODO Items

- [ ] **Team Decision**: Select exact LLM provider (AWS Bedrock vs OpenAI vs local)
- [ ] **Team Decision**: Choose embedding model (OpenAI ada-002 vs open-source)
- [ ] **Team Decision**: Select sample repos for demo (2-3 repos of varying sizes)
- [ ] **Infrastructure**: Set up AWS/GCP account for deployment
- [ ] **Security**: Configure secrets manager and encryption keys
- [ ] **Monitoring**: Set up Prometheus + Grafana dashboards
- [ ] **Documentation**: Create user guide and API documentation
- [ ] **Demo**: Prepare presentation slides and talking points

## Appendix

### References
- Source: SourceMind.pdf :contentReference[oaicite:0]{index=0}
- Team: ByteHub
- Track: Build an AI-powered solution that helps people learn faster, work smarter, or become more productive while building or understanding technology

### Design Notes
- Wireframes and architecture diagrams referenced in the pitch deck (pages 6-8) have been translated into mermaid diagrams and textual descriptions in this specification
- "Design are samples on how the project would look designed with snitch" (from original deck)
- Technology choices finalized based on hackathon requirements and team expertise

### Glossary
- **RAG**: Retrieval-Augmented Generation
- **AST**: Abstract Syntax Tree
- **LLM**: Large Language Model
- **FAISS**: Facebook AI Similarity Search
- **JWT**: JSON Web Token
