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
document_type: "Requirements Specification"
---

# SourceMind Requirements Specification

## Executive Summary

SourceMind is an AI-powered platform designed to transform complex codebases into interactive visual architectures with contextual explanations. This document defines the functional and non-functional requirements, API contracts, data models, user stories, and quality assurance plan for the MVP and post-MVP phases.

### Project Context
- **Team**: ByteHub
- **Lead**: Nellai Abiram
- **Event**: AI for Bharat Hackathon
- **Track**: Build an AI-powered solution that helps people learn faster, work smarter, or become more productive while building or understanding technology

### Problem Statement
Developers and students spend excessive time understanding unfamiliar codebases due to poor documentation, missing context, and lack of visual explanations. This slows learning, onboarding, collaboration, and contribution.

### Solution Summary
SourceMind converts codebases into clear visual architectures, explains component interactions and data flow, and provides LLM-backed Q&A with source references to reduce understanding time and improve developer productivity.

## Functional Requirements

### FR-001: Repository Ingestion
**Priority**: Must-Have (MVP)

**Description**: System shall accept GitHub repository URLs and ingest the codebase for analysis.

**Inputs**:
- Repository URL (string, required)
- Branch name (string, optional, default: main/master)
- Private access token (string, optional, for private repos)
- Retention preference (boolean, optional, default: false for ephemeral)

**Outputs**:
- Job ID (UUID)
- HTTP 202 Accepted status
- Job status URL

**Acceptance Criteria**:
1. Valid public repo URL creates job and returns job_id within 2 seconds
2. Invalid URL returns HTTP 400 with error message
3. Private repo with valid token successfully clones
4. Private repo without token returns HTTP 401
5. Job is queued and processing begins within 5 seconds
6. System validates URL format before processing

**Business Rules**:
- Maximum repo size: 10GB (configurable)
- Supported platforms: GitHub (MVP), GitLab/Bitbucket (post-MVP)
- Default retention: 24 hours (ephemeral)
- Rate limit: 10 ingestions per user per hour

---

### FR-002: Repository Parsing and Language Detection
**Priority**: Must-Have (MVP)

**Description**: System shall parse repository files, detect programming languages, and create a manifest.

**Inputs**:
- Cloned repository files
- File paths and extensions

**Outputs**:
- Language summary (object with language: file_count)
- File manifest (array of file paths with metadata)
- Total file count
- Repository size in bytes

**Acceptance Criteria**:
1. Detects top 10 programming languages accurately (>95% accuracy)
2. Creates manifest.json with all files listed
3. Excludes binary files, images, and common ignore patterns (.git, node_modules)
4. Handles multi-language repositories correctly
5. Completes parsing for <1000 files in <10 seconds

**Business Rules**:
- Supported languages: JavaScript, TypeScript, Python, Java, Go, Rust, C++, Ruby, PHP, C# (MVP)
- File size limit per file: 10MB
- Skip files: binaries, media, dependencies, build artifacts

---

### FR-003: Semantic Chunking
**Priority**: Must-Have (MVP)

**Description**: System shall split source code files into semantic chunks with overlap for embedding generation.

**Inputs**:
- Parsed source code files
- Language type
- File path and line numbers

**Outputs**:
- Array of chunks with metadata:
  - chunk_id (UUID)
  - file_path (string)
  - start_line (number)
  - end_line (number)
  - text_content (string)
  - language (string)
  - size_bytes (number)

**Acceptance Criteria**:
1. Chunks respect function/class boundaries (AST-aware)
2. Chunk size: 200-500 tokens (configurable)
3. Overlap: 50 tokens between adjacent chunks
4. Preserves code context (imports, class definitions)
5. Handles edge cases: empty files, single-line files, very large files

**Business Rules**:
- Use tree-sitter for AST parsing
- Fallback to line-based chunking if AST parsing fails
- Store chunk metadata in PostgreSQL
- Link chunks to original file and line numbers

---

### FR-004: Embedding Generation
**Priority**: Must-Have (MVP)

**Description**: System shall generate vector embeddings for code chunks and store them in a vector database.

**Inputs**:
- Code chunks with metadata
- Embedding model configuration

**Outputs**:
- Vector embeddings (array of floats)
- Vector IDs mapped to chunk IDs
- Embedding metadata (model, dimensions, timestamp)

**Acceptance Criteria**:
1. Generates embeddings for all chunks successfully
2. Batch processing: 1000 chunks per minute minimum
3. Stores embeddings in FAISS with correct dimensionality
4. Handles API failures with retry logic (3 attempts)
5. Tracks embedding generation progress

**Business Rules**:
- Embedding model: OpenAI text-embedding-ada-002 or equivalent
- Dimensions: 1536 (OpenAI) or model-specific
- Batch size: 100 chunks per API call
- Retry delay: exponential backoff (1s, 2s, 4s)

---

### FR-005: Architecture Diagram Generation
**Priority**: Must-Have (MVP)

**Description**: System shall analyze code dependencies and generate interactive architecture diagrams in mermaid format.

**Inputs**:
- Parsed repository with import/dependency information
- Module relationships
- File structure

**Outputs**:
- Mermaid diagram markdown (string)
- Diagram metadata (nodes, edges, layout)
- Exportable formats: PNG, SVG (via mermaid CLI)

**Acceptance Criteria**:
1. Generates valid mermaid syntax that renders without errors
2. Shows module dependencies and relationships
3. Identifies entry points and core modules
4. Completes generation for <500 files in <30 seconds
5. Handles circular dependencies gracefully
6. Provides zoom and pan interactions in UI

**Business Rules**:
- Maximum nodes in diagram: 100 (group smaller modules)
- Layout algorithm: hierarchical or force-directed
- Color coding by module type or language
- Cache diagrams by repo_id + commit_hash

---

### FR-006: Semantic Code Search
**Priority**: Must-Have (MVP)

**Description**: System shall perform semantic search over code chunks using vector similarity.

**Inputs**:
- User query (string)
- Repository ID
- Number of results (optional, default: 5)

**Outputs**:
- Array of relevant chunks with:
  - chunk_id
  - file_path
  - start_line, end_line
  - snippet (text content)
  - similarity_score (0-1)

**Acceptance Criteria**:
1. Returns top-k most relevant chunks within 1 second
2. Similarity scores are normalized (0-1 range)
3. Results are ranked by relevance
4. Handles queries in natural language
5. Returns empty array if no relevant results (score < 0.5)

**Business Rules**:
- Default k: 5 chunks
- Maximum k: 20 chunks
- Minimum similarity threshold: 0.5
- Query embedding uses same model as code embeddings

---

### FR-007: AI-Powered Question Answering
**Priority**: Must-Have (MVP)

**Description**: System shall answer user questions about the codebase using LLM with retrieved context.

**Inputs**:
- User question (string)
- Repository ID
- Retrieved context chunks (from semantic search)

**Outputs**:
- Answer text (string)
- Confidence score (0-1)
- Source references (array):
  - file_path
  - start_line
  - end_line
  - snippet (quoted text)
- Response time (milliseconds)

**Acceptance Criteria**:
1. Provides grounded answers with ≥1 source reference
2. Confidence score reflects answer quality
3. Quotes exact code snippets from sources
4. Responds within 3 seconds (p95)
5. Handles "I don't know" cases gracefully (confidence < 0.3)
6. Hallucination rate < 10% (measured by source verification)

**Business Rules**:
- LLM provider: AWS Bedrock / OpenAI / local model (configurable)
- Context window: 4000 tokens maximum
- Include system prompt: "Answer based only on provided code context. Quote sources with file and line numbers."
- Temperature: 0.2 (low for factual accuracy)
- Max tokens: 500 for answer

---

### FR-008: Job Status Tracking
**Priority**: Must-Have (MVP)

**Description**: System shall track and report the status of repository ingestion jobs.

**Inputs**:
- Job ID (UUID)

**Outputs**:
- Job state (queued, processing, completed, failed)
- Progress percentage (0-100)
- Current step description
- Repository ID (if completed)
- Error message (if failed)
- Timestamps (created, started, completed)

**Acceptance Criteria**:
1. Status updates in real-time (polling interval: 2 seconds)
2. Progress accurately reflects completion (parsing: 30%, embedding: 60%, diagram: 90%)
3. Failed jobs include actionable error messages
4. Completed jobs return repo_id for further queries
5. Job history retained for 7 days

**Business Rules**:
- Job states: queued → processing → completed/failed
- Timeout: 10 minutes for ingestion (configurable by repo size)
- Automatic cleanup of failed jobs after 24 hours

---

### FR-009: Privacy and Data Retention
**Priority**: Must-Have (MVP)

**Description**: System shall implement privacy-by-default with ephemeral storage and opt-in persistence.

**Inputs**:
- Retention preference (boolean, from ingestion request)
- User consent for persistence

**Outputs**:
- Retention policy applied to repo data
- Expiration timestamp (retained_until)
- Deletion confirmation (for expired data)

**Acceptance Criteria**:
1. Default retention: 24 hours (ephemeral)
2. Opt-in persistence requires explicit user consent
3. Expired data automatically deleted (daily cleanup job)
4. User can delete their data on-demand
5. No data shared with third parties
6. Audit log for data access and deletion

**Business Rules**:
- Ephemeral retention: 24 hours from creation
- Persistent retention: 90 days (configurable)
- Cleanup job runs daily at 2 AM UTC
- User deletion requests processed within 24 hours
- Secrets and tokens never logged or persisted

---

### FR-010: Secrets Redaction
**Priority**: Must-Have (MVP)

**Description**: System shall detect and redact secrets before sending code to LLM services.

**Inputs**:
- Code chunks with potential secrets
- Redaction patterns (API keys, tokens, passwords)

**Outputs**:
- Sanitized code chunks with secrets replaced by placeholders
- Redaction log (for audit)

**Acceptance Criteria**:
1. Detects common secret patterns (API keys, AWS keys, tokens, passwords)
2. Redacts secrets with placeholder: `[REDACTED_SECRET]`
3. Preserves code structure and readability
4. Logs redaction events for security audit
5. Handles false positives gracefully (e.g., example keys in comments)

**Business Rules**:
- Redaction patterns: regex-based + ML-based detection
- Apply redaction before embedding generation and LLM calls
- Never store original secrets in logs or databases
- Alert on high-confidence secret detection

---

## Non-Functional Requirements

### NFR-001: Performance
**Category**: Performance

**Requirements**:
1. Diagram generation for repos <500 files: <30 seconds
2. Query response time: <3 seconds (p95)
3. Embedding generation: 1000 chunks per minute minimum
4. API response time: <500ms (p95) for non-processing endpoints
5. Concurrent users: 100+ simultaneous users supported

**Measurement**:
- Load testing with Apache JMeter or k6
- Prometheus metrics for response times
- Performance benchmarks in CI/CD pipeline

---

### NFR-002: Scalability
**Category**: Scalability

**Requirements**:
1. Horizontal scaling for API servers (stateless design)
2. Queue-based job processing for large repos
3. Database connection pooling (min: 10, max: 100)
4. Caching strategy with Redis (TTL: 1 hour for diagrams)
5. Auto-scaling based on CPU/memory thresholds (70%)

**Measurement**:
- Kubernetes HPA (Horizontal Pod Autoscaler) metrics
- Queue depth monitoring
- Database connection pool utilization

---

### NFR-003: Security
**Category**: Security

**Requirements**:
1. HTTPS/TLS 1.3 for all API communication
2. JWT-based authentication with 1-hour expiration
3. Rate limiting: 100 requests per minute per user
4. Input validation and sanitization (prevent injection attacks)
5. Secrets encrypted at rest (AES-256)
6. Private tokens stored in secrets manager (AWS Secrets Manager / HashiCorp Vault)
7. CORS policy: whitelist allowed origins
8. Security headers: CSP, X-Frame-Options, HSTS

**Measurement**:
- Security audit with OWASP ZAP
- Penetration testing
- Dependency vulnerability scanning (Snyk / Dependabot)

---

### NFR-004: Reliability
**Category**: Reliability

**Requirements**:
1. Uptime: 99% target for demo period
2. Graceful degradation on service failures
3. Job retry mechanism: 3 attempts with exponential backoff
4. Circuit breaker for external API calls (LLM, embeddings)
5. Health check endpoints for all services
6. Database backups: daily snapshots

**Measurement**:
- Uptime monitoring with Pingdom / UptimeRobot
- Error rate tracking in Prometheus
- Mean time to recovery (MTTR) < 15 minutes

---

### NFR-005: Observability
**Category**: Monitoring & Logging

**Requirements**:
1. Structured logging (JSON format) with correlation IDs
2. Log levels: DEBUG, INFO, WARN, ERROR
3. Metrics collection: request rate, error rate, latency, queue depth
4. Distributed tracing for request flows
5. Alerting on critical errors and performance degradation
6. Dashboard for key metrics (Grafana)

**Measurement**:
- Log aggregation with ELK stack or CloudWatch
- Prometheus + Grafana dashboards
- Alert response time < 5 minutes

---

### NFR-006: Usability
**Category**: User Experience

**Requirements**:
1. Responsive design (mobile, tablet, desktop)
2. Loading states and progress indicators
3. Error messages: clear, actionable, user-friendly
4. Accessibility: WCAG 2.1 AA compliance (target)
5. Keyboard navigation support
6. Diagram zoom, pan, and export features

**Measurement**:
- User testing sessions
- Accessibility audit with axe DevTools
- Page load time < 2 seconds

---

## API Contracts

### POST /api/repos/ingest
**Description**: Ingest a GitHub repository for analysis


**Request**:
```json
{
  "url": "https://github.com/expressjs/express",
  "branch": "main",
  "private_token": "ghp_xxxxxxxxxxxx",
  "retain": false
}
```

**Response** (202 Accepted):
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status_url": "/api/repos/550e8400-e29b-41d4-a716-446655440000/status",
  "message": "Repository ingestion started"
}
```

**Error Response** (400 Bad Request):
```json
{
  "error": "Invalid repository URL",
  "code": "INVALID_URL",
  "details": "URL must be a valid GitHub repository"
}
```

---

### GET /api/repos/{job_id}/status
**Description**: Get the status of a repository ingestion job

**Response** (200 OK - Processing):
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "state": "processing",
  "progress": 65,
  "current_step": "Generating embeddings",
  "created_at": "2026-02-15T10:30:00Z",
  "started_at": "2026-02-15T10:30:05Z"
}
```

**Response** (200 OK - Completed):
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "state": "completed",
  "progress": 100,
  "repo_id": "repo_abc123",
  "created_at": "2026-02-15T10:30:00Z",
  "started_at": "2026-02-15T10:30:05Z",
  "completed_at": "2026-02-15T10:32:30Z"
}
```

**Response** (200 OK - Failed):
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "state": "failed",
  "progress": 45,
  "error": "Repository clone failed: authentication required",
  "error_code": "AUTH_REQUIRED",
  "created_at": "2026-02-15T10:30:00Z",
  "failed_at": "2026-02-15T10:31:15Z"
}
```

---

### GET /api/repos/{repo_id}/diagram
**Description**: Retrieve the architecture diagram for a repository

**Response** (200 OK):
```json
{
  "repo_id": "repo_abc123",
  "mermaid": "graph TB\n  A[Express App] --> B[Router]\n  B --> C[Middleware]\n  C --> D[Controllers]",
  "metadata": {
    "nodes": 15,
    "edges": 22,
    "generated_at": "2026-02-15T10:32:25Z"
  },
  "export_urls": {
    "png": "/api/repos/repo_abc123/diagram.png",
    "svg": "/api/repos/repo_abc123/diagram.svg"
  }
}
```

---

### POST /api/query
**Description**: Ask a question about a repository


**Request**:
```json
{
  "repo_id": "repo_abc123",
  "question": "How does the authentication middleware work?"
}
```

**Response** (200 OK):
```json
{
  "answer": "The authentication middleware verifies JWT tokens in the Authorization header. It extracts the token, validates the signature using the secret key, and attaches the decoded user object to the request. If validation fails, it returns a 401 Unauthorized response.",
  "confidence": 0.87,
  "sources": [
    {
      "file": "src/middleware/auth.js",
      "start_line": 15,
      "end_line": 28,
      "snippet": "function authenticate(req, res, next) {\n  const token = req.headers.authorization?.split(' ')[1];\n  if (!token) return res.status(401).json({ error: 'No token provided' });\n  \n  try {\n    const decoded = jwt.verify(token, process.env.JWT_SECRET);\n    req.user = decoded;\n    next();\n  } catch (err) {\n    return res.status(401).json({ error: 'Invalid token' });\n  }\n}"
    }
  ],
  "response_time_ms": 1250
}
```

**Response** (200 OK - Low Confidence):
```json
{
  "answer": "I don't have enough information to answer this question confidently based on the available code.",
  "confidence": 0.25,
  "sources": [],
  "response_time_ms": 800
}
```

---

## Data Models

### Repo Table
```sql
CREATE TABLE repos (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  url VARCHAR(500) NOT NULL,
  branch VARCHAR(100) DEFAULT 'main',
  commit_hash VARCHAR(40) NOT NULL,
  language_summary JSONB,
  file_count INTEGER NOT NULL,
  size_bytes BIGINT NOT NULL,
  user_id UUID REFERENCES users(id),
  retained_until TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_id (user_id),
  INDEX idx_retained_until (retained_until)
);
```

### Chunk Table
```sql
CREATE TABLE chunks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  repo_id UUID NOT NULL REFERENCES repos(id) ON DELETE CASCADE,
  file_path VARCHAR(1000) NOT NULL,
  start_line INTEGER NOT NULL,
  end_line INTEGER NOT NULL,
  text_content TEXT NOT NULL,
  text_hash VARCHAR(64) NOT NULL,
  size_bytes INTEGER NOT NULL,
  language VARCHAR(50),
  embedding_id VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_repo_id (repo_id),
  INDEX idx_file_path (file_path),
  INDEX idx_embedding_id (embedding_id)
);
```

### Job Table
```sql
CREATE TABLE jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  repo_id UUID REFERENCES repos(id) ON DELETE SET NULL,
  state VARCHAR(20) NOT NULL CHECK (state IN ('queued', 'processing', 'completed', 'failed')),
  progress INTEGER DEFAULT 0 CHECK (progress >= 0 AND progress <= 100),
  current_step VARCHAR(200),
  error_message TEXT,
  error_code VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW(),
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  failed_at TIMESTAMP,
  INDEX idx_state (state),
  INDEX idx_created_at (created_at)
);
```

### User Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'admin')),
  created_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP,
  INDEX idx_email (email)
);
```

---

## User Stories

### US-001: Repository Ingestion (Student)
**As a** student learning a new framework  
**I want to** submit a GitHub repo URL and see it analyzed  
**So that** I can understand the codebase structure quickly

**Acceptance Tests**:
1. Given I'm on the ingest page, when I paste a valid repo URL and click "Analyze", then I see a job status page
2. Given the job is processing, when I wait, then I see progress updates every 2 seconds
3. Given the job completes, when I view the results, then I see an architecture diagram and file tree

---

### US-002: Visual Architecture Exploration (New Hire)
**As a** new developer joining a team  
**I want to** see an interactive architecture diagram of the codebase  
**So that** I can understand component relationships without reading all the code

**Acceptance Tests**:
1. Given a completed repo analysis, when I view the diagram, then I see modules and their dependencies
2. Given I'm viewing the diagram, when I click a node, then I see the corresponding files and code
3. Given I want to share the diagram, when I click export, then I can download PNG or SVG

---

### US-003: Code Question Answering (Open-Source Contributor)
**As an** open-source contributor  
**I want to** ask questions about the codebase in natural language  
**So that** I can find relevant code without extensive searching

**Acceptance Tests**:
1. Given I'm viewing a repo, when I type a question and submit, then I get an answer within 3 seconds
2. Given the answer is provided, when I review it, then I see source code snippets with file and line references
3. Given I click a source reference, when the code viewer opens, then I see the exact code highlighted

---

### US-004: Privacy Control (Security-Conscious Developer)
**As a** developer working with private code  
**I want to** control how long my repo data is stored  
**So that** I can ensure my code is not retained longer than necessary

**Acceptance Tests**:
1. Given I'm ingesting a repo, when I don't check "retain", then data is deleted after 24 hours
2. Given I check "retain", when I submit, then I see a confirmation that data will be kept for 90 days
3. Given I want to delete my data, when I click "Delete", then all repo data is removed within 24 hours

---

## Quality Assurance Plan

### Unit Testing
**Scope**: Individual functions and modules

**Test Cases**:
1. **Parser Tests**
   - Test language detection for 10+ languages
   - Test chunking algorithm with various file sizes
   - Test AST parsing for valid and invalid syntax

2. **Embedding Tests**
   - Test batch processing with mock API
   - Test retry logic on API failures
   - Test vector storage and retrieval

3. **API Tests**
   - Test all endpoints with valid inputs
   - Test error handling for invalid inputs
   - Test authentication and authorization

**Tools**: Jest, Mocha, or Vitest

**Coverage Target**: 80% code coverage

---

### Integration Testing
**Scope**: Component interactions

**Test Cases**:
1. **End-to-End Ingestion**
   - Ingest sample repo → verify manifest → check embeddings → validate diagram

2. **Q&A Pipeline**
   - Submit question → verify semantic search → check LLM call → validate sources

3. **Cache Invalidation**
   - Ingest same repo twice → verify cache hit → update repo → verify cache miss

**Tools**: Supertest, Playwright

---

### E2E Demo Test
**Scope**: Full user journey

**Test Scenario**:
1. Navigate to ingest page
2. Submit public repo URL: `https://github.com/expressjs/express`
3. Wait for job completion (monitor status)
4. Verify diagram renders correctly
5. Ask 5 test questions:
   - "What is the main entry point?"
   - "How does routing work?"
   - "What middleware is used?"
   - "How are errors handled?"
   - "What is the authentication flow?"
6. Verify each answer has ≥1 source reference
7. Check privacy settings applied (24-hour retention)

**Tools**: Cypress, Playwright

---

### Performance Testing
**Scope**: Load and stress testing

**Test Cases**:
1. **Concurrent Users**: 100 simultaneous users submitting queries
2. **Large Repo**: Ingest repo with 5000 files
3. **Query Load**: 1000 queries per minute
4. **Diagram Generation**: Measure time for repos of varying sizes (100, 500, 1000 files)

**Tools**: k6, Apache JMeter

**Acceptance Criteria**:
- p95 response time < 3 seconds for queries
- Diagram generation < 30 seconds for <500 files
- No errors under 100 concurrent users

---

### Security Testing
**Scope**: Vulnerability assessment

**Test Cases**:
1. **Injection Attacks**: SQL injection, XSS, command injection
2. **Authentication**: JWT token validation, expiration, refresh
3. **Authorization**: Role-based access control
4. **Secrets**: Verify redaction of API keys, tokens, passwords
5. **Rate Limiting**: Verify 100 req/min limit enforced

**Tools**: OWASP ZAP, Burp Suite

---

## Monitoring & Logging Requirements

### Metrics to Capture

**Application Metrics**:
- Request rate (requests per second)
- Error rate (errors per second, by endpoint)
- Response time (p50, p95, p99)
- Active users (concurrent sessions)

**Job Metrics**:
- Job queue depth
- Job processing time (by repo size)
- Job success/failure rate
- Retry count per job

**Resource Metrics**:
- CPU utilization (per service)
- Memory usage (per service)
- Database connection pool usage
- Redis cache hit/miss ratio

**Business Metrics**:
- Repos ingested per day
- Questions asked per day
- Average confidence score
- User retention (7-day, 30-day)

### Logging Requirements

**Log Format**: JSON structured logs

**Required Fields**:
- timestamp (ISO 8601)
- level (DEBUG, INFO, WARN, ERROR)
- service (api, parser, embeddings, llm)
- correlation_id (UUID for request tracing)
- user_id (if authenticated)
- message (log message)
- metadata (additional context)

**Log Retention**:
- DEBUG: 1 day
- INFO: 7 days
- WARN: 30 days
- ERROR: 90 days

---

## Privacy & Compliance Checklist

### Privacy Requirements
- [ ] Default ephemeral retention (24 hours)
- [ ] Explicit opt-in for persistence
- [ ] User data deletion on request (within 24 hours)
- [ ] No data sharing with third parties
- [ ] Secrets redaction before LLM processing
- [ ] Encrypted storage for private tokens
- [ ] Audit log for data access and deletion

### Compliance Considerations
- [ ] GDPR: Right to erasure, data portability
- [ ] CCPA: Data disclosure, opt-out mechanisms
- [ ] SOC 2: Access controls, encryption, monitoring
- [ ] ISO 27001: Information security management

### Security Checklist
- [ ] HTTPS/TLS 1.3 for all communication
- [ ] JWT authentication with short expiration
- [ ] Rate limiting per user/IP
- [ ] Input validation and sanitization
- [ ] Secrets encrypted at rest (AES-256)
- [ ] Security headers (CSP, HSTS, X-Frame-Options)
- [ ] Dependency vulnerability scanning
- [ ] Regular security audits

---

## Deployment & Runbook

### Deployment Architecture

**Development Environment**:
- Docker Compose for local development
- Hot reload for frontend and backend
- Local PostgreSQL and Redis containers
- Mock LLM and embedding services (optional)

**Staging Environment**:
- Kubernetes cluster (3 nodes)
- Managed PostgreSQL (AWS RDS / GCP Cloud SQL)
- Managed Redis (AWS ElastiCache / GCP Memorystore)
- Real LLM and embedding services

**Production Environment** (Post-MVP):
- Kubernetes cluster with auto-scaling (5-20 nodes)
- Multi-AZ database deployment
- CDN for static assets (CloudFront / Cloudflare)
- Load balancer with SSL termination

### Deployment Steps

1. **Build Docker Images**
   ```bash
   docker build -t sourcemind-api:latest ./api
   docker build -t sourcemind-frontend:latest ./frontend
   ```

2. **Push to Registry**
   ```bash
   docker push sourcemind-api:latest
   docker push sourcemind-frontend:latest
   ```

3. **Deploy to Kubernetes**
   ```bash
   kubectl apply -f k8s/namespace.yaml
   kubectl apply -f k8s/secrets.yaml
   kubectl apply -f k8s/configmap.yaml
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   kubectl apply -f k8s/ingress.yaml
   ```

4. **Run Database Migrations**
   ```bash
   kubectl exec -it api-pod -- npm run migrate
   ```

5. **Verify Deployment**
   ```bash
   kubectl get pods -n sourcemind
   kubectl logs -f deployment/api -n sourcemind
   curl https://api.sourcemind.dev/health
   ```

### Runbook

**Common Operations**:

1. **Scale API Service**
   ```bash
   kubectl scale deployment api --replicas=5 -n sourcemind
   ```

2. **View Logs**
   ```bash
   kubectl logs -f deployment/api -n sourcemind --tail=100
   ```

3. **Restart Service**
   ```bash
   kubectl rollout restart deployment/api -n sourcemind
   ```

4. **Database Backup**
   ```bash
   pg_dump -h db-host -U user -d sourcemind > backup.sql
   ```

5. **Clear Redis Cache**
   ```bash
   redis-cli -h redis-host FLUSHDB
   ```

**Troubleshooting**:

- **High Error Rate**: Check logs for exceptions, verify external API status (LLM, embeddings)
- **Slow Queries**: Check database query performance, add indexes if needed
- **Job Stuck**: Check queue depth, restart worker pods, verify external API connectivity
- **Out of Memory**: Check memory usage per pod, increase limits, investigate memory leaks

---

## TODO Items

### Team Decisions Required
- [ ] **LLM Provider**: Select AWS Bedrock vs OpenAI vs local model (consider cost, latency, privacy)
- [ ] **Embedding Model**: Choose OpenAI ada-002 vs open-source (e.g., sentence-transformers)
- [ ] **Vector DB**: Finalize FAISS (self-hosted) vs Pinecone (managed)
- [ ] **Sample Repos**: Select 2-3 repos for demo (varying sizes: small, medium, large)
- [ ] **Deployment Platform**: AWS vs GCP vs Azure (consider credits, team expertise)

### Infrastructure Setup
- [ ] Set up cloud account (AWS/GCP/Azure)
- [ ] Configure secrets manager for API keys and tokens
- [ ] Set up CI/CD pipeline (GitHub Actions)
- [ ] Configure monitoring (Prometheus + Grafana)
- [ ] Set up log aggregation (ELK / CloudWatch)

### Development Tasks
- [ ] Initialize project structure (monorepo vs multi-repo)
- [ ] Set up Docker development environment
- [ ] Create database schema and migrations
- [ ] Implement authentication service
- [ ] Build API endpoints (ingest, status, diagram, query)
- [ ] Develop frontend components (ingest, explorer, Q&A)
- [ ] Integrate LLM and embedding services
- [ ] Implement caching layer
- [ ] Write unit and integration tests
- [ ] Create E2E demo test

### Documentation
- [ ] API documentation (OpenAPI/Swagger)
- [ ] User guide (how to use SourceMind)
- [ ] Developer guide (how to contribute)
- [ ] Deployment guide (how to deploy)
- [ ] Architecture decision records (ADRs)

### Demo Preparation
- [ ] Prepare presentation slides
- [ ] Create demo video (3-5 minutes)
- [ ] Write submission document
- [ ] Test demo flow end-to-end
- [ ] Prepare Q&A for judges

---

## Appendix

### References
- **Source**: SourceMind.pdf :contentReference[oaicite:0]{index=0}
- **Team**: ByteHub
- **Lead**: Nellai Abiram
- **Event**: AI for Bharat Hackathon
- **Track**: Build an AI-powered solution that helps people learn faster, work smarter, or become more productive while building or understanding technology

### Design Notes
- Wireframes and architecture diagrams referenced in the pitch deck (pages 6-8) have been translated into API contracts, data models, and textual descriptions in this requirements document
- "Design are samples on how the project would look designed with snitch" (from original deck)
- Technology choices finalized based on hackathon requirements and team expertise

### Glossary
- **RAG**: Retrieval-Augmented Generation - technique combining semantic search with LLM generation
- **AST**: Abstract Syntax Tree - tree representation of source code structure
- **LLM**: Large Language Model - AI model for natural language understanding and generation
- **FAISS**: Facebook AI Similarity Search - library for efficient similarity search
- **JWT**: JSON Web Token - standard for secure authentication
- **Mermaid**: Markdown-like syntax for generating diagrams
- **Vector Embedding**: Numerical representation of text for semantic similarity
- **Semantic Chunking**: Splitting code into meaningful segments respecting syntax boundaries

### Change Log
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2026-02-15 | Kiro | Initial requirements specification based on SourceMind.pdf |

---

**Document Status**: Draft  
**Next Review**: 2026-02-16  
**Approval Required**: Team Lead, Technical Architect
