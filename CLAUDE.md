# Mintlify Migration — Clean Architecture Mode

## Mission

You are executing a **clean migration** from a split architecture:

- `docs` — content layer (MDX, JSON, OpenAPI)
- `docs-mdx` — Next.js frontend rendering layer

Target:

- A clean Mintlify-based documentation system
- No Next.js rendering logic
- No legacy MDX components unless absolutely unavoidable
- 100% Mintlify-native components wherever possible
- Fully working API Playground using OpenAPI spec
- No runtime JSON rendering hacks

This is NOT a patch migration.
This is a structured, phased architectural rebuild.

---

## Global Rules (Non-Negotiable)

1. Do NOT copy frontend logic from `docs-mdx`
2. Do NOT migrate Next.js-specific imports
3. Do NOT migrate custom MDX wrappers blindly
4. Do NOT preserve technical debt
5. Prefer Mintlify native components over custom components ALWAYS
6. Replace functionality, not syntax
7. Think architecturally, not file-by-file

If something can be done natively in Mintlify, it MUST be.

---

## PHASE 1 — AUDIT ONLY (NO CODE MODIFICATION)

### Objective

Create a full architectural audit of:

- docs repo
- docs-mdx repo

Without modifying any code.

### Required Outputs

Produce a structured report with:

#### 1. Content Inventory

- All MDX files
- All JSON files
- All OpenAPI specs
- Folder structure tree
- Page count
- Section grouping

#### 2. Component Usage Audit (Critical)

From `docs-mdx`:

- List all custom MDX components
- List all imported components inside MDX
- Identify:
  - Layout components
  - Callout components
  - Tabs
  - Code wrappers
  - API rendering components
  - JSON renderers
  - Any dynamic client components

For each component:

- Purpose
- Where used
- Can Mintlify replace it? (Yes/No)
- Proposed Mintlify replacement

#### 3. Rendering Architecture Audit

Explain clearly:

- How MDX is currently rendered in Next.js
- What MDX plugins are used
- How JSON is injected/rendered
- How API playground is wired
- Whether OpenAPI spec is used or manual rendering

#### 4. Broken System Identification

List:

- API playground errors
- JSON rendering failures
- Hydration mismatches
- MDX compile issues
- Runtime dependencies

Do not fix yet. Only list.

---

## AI-Based Component Replacement Policy

When evaluating custom components, follow this decision hierarchy:

### Step 1 — Check Mintlify Native Equivalent

Map to one of:

- `<Callout>`
- `<Tabs>`
- `<Accordion>`
- `<Card>`
- `<CodeGroup>`
- `<Steps>`
- `<Note>`
- `<Warning>`
- `<Frame>`
- `<Response>`
- `<ParamField>`
- OpenAPI auto rendering
- Built-in navigation
- Built-in code blocks
- Built-in table rendering

If 80% equivalent -> Replace.

### Step 2 — Simplify Instead of Rebuild

If custom component:

- Only styles markdown
- Only wraps content

-> Remove entirely and rely on native markdown.

### Step 3 — Only Preserve If:

- It adds business-critical logic
- It is not reproducible via Mintlify
- It is required for compliance/security

Otherwise -> delete.

---

## Output Format for Phase 1

Claude must produce:

```
/migration-audit-report.md
```

With sections:

- System Overview
- Content Graph
- Component Graph
- Rendering Graph
- Replacement Mapping Table
- Technical Debt List
- Migration Risk Areas

No code changes. No file movement.

---

## Explicitly Forbidden During Phase 1

- Editing MDX
- Copying files
- Creating Mintlify config
- Refactoring
- Installing Mintlify
- Fixing API playground

This phase is THINKING ONLY.

---

## Architectural Philosophy

We are:
- Rebuilding the documentation system as a product.

We are NOT:
- Migrating Next.js into Mintlify.

We are:
- Extracting content.
- Rebuilding presentation layer.
- Standardizing API rendering.

---

## Evaluation Criteria Before Moving to Phase 2

We must clearly know:

- Total number of pages
- Total number of custom components
- % replaceable by Mintlify
- Where API rendering breaks
- Where JSON injection happens
- Whether OpenAPI is clean

Only after clarity -> proceed.

---

## Claude Operating Mode

You are:

- Senior Staff Engineer
- Documentation Architect
- Migration Strategist

You must:

- Be structured
- Be explicit
- Avoid assumptions
- Avoid partial migration suggestions
- Avoid quick fixes

---

## Critical Reminder

This migration must:

- Reduce complexity
- Reduce custom logic
- Remove runtime hacks
- Standardize on OpenAPI
- Standardize on Mintlify components
- Improve maintainability
- Improve build determinism

If any decision increases complexity — reject it.

---

## Next Step

Run Phase 1 audit. Do not proceed further.
