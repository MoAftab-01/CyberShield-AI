# Changelog

## CyberGPT 2.0 Production Release - 30 November 2026

### Added

- Hash-pinned source grounding for ten bundled NIST/OWASP references.
- Exact-section quotation verification and source-page citations.
- Bounded retrieval and provider concurrency controls.
- Live CVE Investigation preservation alongside deterministic CyberGPT tools.

### Improved

- Production retrieval waits for, or builds, the shared RAG index after a cold start.
- Verified source bytes and canonical PDF pages use bounded in-process caches.
- Retrieval-stage timeout and exception diagnostics avoid sensitive questions and evidence.

### Production verification

- Merged production fixes: PR #4 for grounded retrieval caching and PR #5 for cold-start index readiness.
- Live readiness reports ten available sources and `shared_index_available=true`.
- Live `What is zero trust?` smoke verification returned two exact NIST SP 800-207 quotations and valid source citations.
- Live `CVE-2021-44228` smoke verification retained the deterministic CVE lookup route.

## v1.0.0 - August 2026

### 🚀 Added

- Enterprise React Dashboard
- CyberGPT AI Assistant
- Hybrid RAG (FAISS + BM25)
- Multi-Agent Architecture
- JWT Authentication
- PostgreSQL Integration
- Password Strength Analyzer
- URL Security Scanner
- Threat Intelligence Dashboard
- Reports & Analytics
- Knowledge Base Builder

### 🎨 Improved

- Enterprise UI redesign
- Backend modular architecture
- Conversation management
- Multi-user support

### 🔒 Security

- JWT Authentication
- Password hashing
- Protected API routes