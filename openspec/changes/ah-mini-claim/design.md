## Context

Greenfield project for accident and health insurance small claims processing. Covers full claim lifecycle: submission, document upload, auto-adjudication, manual review, payment integration. Three user roles: policyholders (claim portal), claim adjusters (review workbench), operations staff (admin backend).

External dependencies: insurance core system APIs (policy query, insured verification, payment gateway), third-party services (OCR, SMS/notification).

## Goals / Non-Goals

**Goals:**
- End-to-end digital claim workflow: submission to payment
- Auto-adjudication engine with configurable rules
- Manual review workbench for claims exceeding auto thresholds
- Real-time claim status tracking
- Admin backend: rule config, case management, reporting
- Integration with insurance core and external services

**Non-Goals:**
- Native mobile apps (responsive H5 only)
- Advanced fraud detection (basic rule-based only)
- Direct payment processing (gateway integration only)
- Policy administration or underwriting

## Decisions

### Technology Stack

Backend: Node.js + TypeScript with REST API. Frontend: React + TypeScript. Database: PostgreSQL.

Rationale: TypeScript for type safety and team productivity. Node.js ecosystem mature for API + workflow processing. React well-suited for form-heavy workflows (claim submission). PostgreSQL for data integrity and JSON support for flexible rule config.

### Architecture

Monorepo, layered pattern.
### Adjudication Engine

Rule engine evaluates claims against configurable rules. Outcome: auto-approve, manual-review, or reject.
### Document Storage

Object storage (MinIO/S3) for files, PostgreSQL for metadata and OCR results.

## Risks / Trade-offs

- Auto-adjudication errors: incorrect payouts if rules misconfigured. Mitigation: rule audit log, manual review for edge cases, config change approval workflow.
- External API dependency: core system downtime blocks claims. Mitigation: retry with backoff, async processing queue, graceful degradation.
- Data privacy: sensitive medical documents. Mitigation: encryption at rest and in transit, access control, audit logging.
