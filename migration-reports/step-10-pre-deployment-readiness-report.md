# Step 10 — Pre-Deployment Readiness Report

**Date:** 2026-02-18
**Scope:** Full pre-deployment validation audit
**Status:** COMPLETE
**Recommendation:** **GO** — No blocking issues. Deploy-ready with P2/P3 advisories.

---

## Executive Summary

| Category | Result |
|----------|--------|
| **A. Structural Integrity** | PASS — 0 errors |
| **B. Navigation Integrity** | PASS — 209/209 pages load |
| **C. OpenAPI Validation** | PASS — 25/25 specs valid, 0 critical issues |
| **D. Asset Validation** | PASS — 1 HTTP image URL (P3) |
| **E. SEO & Metadata** | ADVISORY — Titles need enrichment post-launch (P2) |
| **F. Clean Build** | PASS — Build succeeds, 1 benign warning |

| Metric | Value |
|--------|-------|
| Total MDX files scanned | **292** |
| Navigation pages | **209** |
| OpenAPI spec files | **25** |
| Redirects | **59** (all verified HTTP 307 → 200) |
| Blocking issues | **0** |
| Non-blocking warnings | **12** |

---

## A. Structural Integrity

### A.1 Code Fence Balance

| Check | Result |
|-------|--------|
| MDX files scanned | 292 |
| Unbalanced code fences | **0** |

### A.2 Leftover Custom Components

| Check | Result |
|-------|--------|
| Custom components scanned for | 15 (CodeBlockWithCopy, WasPageHelpful, NextPage, MainImage, NestedEndpoints, SDKs, KYC, UMAPPayments, UMAPMandates, ReadMore, Badge, Portion, Row, Element, Heading) |
| Occurrences found | **0** |

All 2,795 original component occurrences have been fully migrated to Mintlify-native equivalents.

### A.3 Empty Href Attributes

| Check | Result |
|-------|--------|
| Empty `href=""` found | **1** |
| Location | `payments/umap/mandates/generic/revoke.mdx:21` |
| Severity | P3 — Known from Step 8A. The href is intentionally empty in the source content (not an email placeholder). |

### A.4 Unbalanced HTML/JSX Tags

| Check | Result |
|-------|--------|
| Tags checked | Tabs, Tab, Accordion, AccordionGroup, Card, CardGroup, Steps, Step, Note, Warning, Tip, Info |
| Unbalanced tags found | **0** |

### A.5 Orphaned OpenAPI References

| Check | Result |
|-------|--------|
| OpenAPI refs in docs.json `openapi` array | 25 |
| Missing spec files | **0** |
| OpenAPI refs in tab groups | 25 |
| Missing tab-level spec files | **0** |

### A.6 Broken Internal Links

| Check | Result |
|-------|--------|
| Broken link targets (pre-Step 9A) | 7 |
| Fixed by Step 9A redirects | 3 (18 link occurrences) |
| Remaining broken targets | **4** (6 occurrences) |

Remaining broken links (all P3):

| Target | References | Notes |
|--------|-----------|-------|
| `/payments/billpay/pre-built-screens/quickstart/api/polling` | 2 | Deprecated content, not migrated |
| `/payments/billpay/pre-built-screens/quickstart/api/mock-environment` | 2 | Deprecated content, not migrated |
| `/data/account-aggregator/quickstart/apis` | 1 | Old path, page restructured |
| `/payments/billpay/api-integration/deprecated/mock-environment` | 1 | v1 path exists, v2 doesn't |

**Verdict: PASS** — 0 blocking structural issues.

---

## B. Navigation Integrity

### B.1 Page Existence

| Check | Result |
|-------|--------|
| Navigation pages in docs.json | 209 |
| Pages with .mdx file on disk | **209/209** |
| Missing pages | **0** |

### B.2 Live Page Load

| Check | Result |
|-------|--------|
| Pages tested against dev server | 209 |
| Loaded successfully (HTTP 200 + content) | **209/209** |
| "Page Not Found" | **0** |
| Blank/minimal content | **0** |
| Load errors | **0** |

### B.3 Duplicate Slugs

| Check | Result |
|-------|--------|
| Total navigation entries | 209 |
| Duplicate slugs | **0** |

**Verdict: PASS** — 209/209 pages verified.

---

## C. OpenAPI Validation

### C.1 Overall

| Check | Result |
|-------|--------|
| Total spec files | 25 |
| Valid JSON | **25/25** |
| Has openapi/swagger version field | **25/25** |
| External `$ref` values | **0** |
| Broken internal `$ref` values | **0** |
| Total `$ref` count | 1,954 (all internal, all resolve) |
| Localhost in server URLs | **0** |
| Missing required fields (info, paths) | **0** |
| Critical issues | **0** |

### C.2 OpenAPI Version Distribution

| Version | Count |
|---------|-------|
| OpenAPI 3.0.0 | 12 |
| OpenAPI 3.0.1 | 6 |
| OpenAPI 3.0.2 | 2 |
| OpenAPI 3.0.3 | 1 |
| OpenAPI 3.1.0 | 3 |
| Swagger 2.x | 0 |

All 5 specs that were originally Swagger 2.x have been successfully converted to OpenAPI 3.x.

### C.3 Warnings (Non-Blocking)

| File | Warning | Severity |
|------|---------|----------|
| `data/aadhar-lite.json` | Title says "GST verification" (copy-paste error) | P3 |
| `data/ekyc.json` | 6 localhost URLs in example values | P3 |
| `data/esign.json` | 8 localhost URLs in example values | P3 |
| `data/insights.json` + `insights-v1.json` + `insights-v2.json` | OpenAPI 3.1.0 (may have limited Mintlify support) | P2 |
| `payments/bbps.json` | 4 paths use `<angle-bracket>` syntax instead of `{param}` | P3 |
| `payments/upi-deeplinks.json` | 1 path uses `<angle-bracket>` syntax | P3 |

**Verdict: PASS** — 0 blocking OpenAPI issues. 7 files have non-blocking warnings.

---

## D. Asset Validation

### D.1 Image URLs

| Check | Result |
|-------|--------|
| Total image references in MDX | 272 |
| External HTTPS | 270 |
| External HTTP (non-HTTPS) | **1** |
| Absolute local | 0 |
| Relative paths | 0 |
| Missing images | **0** |
| Empty `src` attributes | **0** |

The 1 HTTP image URL:
- **File:** `dev-tools/bridge/overview.mdx:40`
- **URL:** `http://storage.googleapis.com/strapi-assets/latest/bridge-v2-docs/Overview/navigating-bridge.gif`
- **Fix:** Change `http://` to `https://`
- **Severity:** P3

### D.2 Non-Image HTTP URLs in MDX

12 HTTP (non-HTTPS) URLs found in content. All are either:
- JWT RFC specification links (`http://self-issued.info/...`) — 3 occurrences
- Government reference links (`http://www.niti.gov.in/...`) — 1 occurrence
- Example URLs in code samples (`http://setu.co`, `http://dg-ekyc.setu.co/...`) — 6 occurrences
- Template literal placeholder (`http://\``) — 1 occurrence
- eKYC sandbox URL in example — 1 occurrence

**Severity:** P3 — All are in content/examples, not in functional URLs.

**Verdict: PASS** — 1 fixable HTTP image URL (P3). No missing or broken images.

---

## E. SEO & Metadata

### E.1 Frontmatter Format

| Check | Result |
|-------|--------|
| Pages with Mintlify `title:` frontmatter | **1** (index.mdx only) |
| Pages with old-style `page_title:`/`sidebar_title:` | **291** |
| Pages with no frontmatter at all | **0** |

Mintlify derives `<title>` from the `sidebar_title` frontmatter key or the filename. Pages render correctly but titles are generic.

### E.2 Rendered Title Duplicates

| Check | Result |
|-------|--------|
| Total navigation pages | 209 |
| Unique rendered `<title>` tags | **99** |
| Titles shared by multiple pages | **39** |

Top duplicated titles:

| Title | Pages Sharing It |
|-------|-----------------|
| "Overview - Setu Docs" | 17 pages |
| "Quickstart - Setu Docs" | 17 pages |
| "Notifications - Setu Docs" | 10 pages |
| "Check status - Setu Docs" | 7 pages |
| "Webhooks - Setu Docs" | 5 pages |
| "Create - Setu Docs" | 5 pages |
| "Execute - Setu Docs" | 5 pages |

**Root cause:** Pages use old `sidebar_title` (generic: "Overview", "Quickstart") instead of descriptive Mintlify `title:` frontmatter. Adding `title:` to each page's frontmatter would give unique, SEO-friendly titles like "BBPS BillCollect Overview" instead of "Overview".

**Severity:** P2 — Functional impact is zero (pages render correctly). SEO impact is moderate (search engines see duplicate titles). Can be remediated post-launch with a bulk frontmatter enrichment pass.

### E.3 Landing Page Metadata

| Check | Result |
|-------|--------|
| `index.mdx` has `title:` | YES — "Setu Documentation" |
| `index.mdx` has `description:` | YES — "APIs for payments, data verification, and financial infrastructure" |

**Verdict: ADVISORY** — Pages render correctly. SEO title enrichment recommended as P2 follow-up.

---

## F. Clean Build

### F.1 Build Output

| Check | Result |
|-------|--------|
| Build status | **Success** (`✓ preview ready`) |
| Build warnings | **1** (benign) |
| Build errors | **0** |

The single warning:
```
warning - Error validating OpenAPI file /docs.json: Error: Failed to validate OpenAPI schema:
Unknown path: Can't find supported Swagger/OpenAPI version in specification
```

**Explanation:** Mintlify's file scanner attempts to validate `docs.json` (the config file) as an OpenAPI spec. This is expected behavior — it's not an OpenAPI spec, and the warning is harmless. This appears in every Mintlify build and does not affect functionality.

### F.2 Server Verification

| Check | Result |
|-------|--------|
| Dev server starts | YES |
| All 209 content pages load | YES |
| All 59 redirects work (HTTP 307) | YES |
| Deleted routes show "Page Not Found" | YES |
| API tabs render | YES |

---

## Issue Summary

### Blocking Issues: 0

None. The site is deploy-ready.

### Non-Blocking Warnings: 12

| # | Category | Issue | Severity | Action |
|---|----------|-------|----------|--------|
| 1 | SEO | 208 pages lack Mintlify `title:` frontmatter | P2 | Bulk enrichment post-launch |
| 2 | SEO | 39 duplicate rendered `<title>` tags | P2 | Fixed by #1 |
| 3 | OpenAPI | 3 Insights specs use OpenAPI 3.1.0 | P2 | Monitor Mintlify compatibility |
| 4 | Asset | 1 HTTP image URL in bridge overview | P3 | Change to HTTPS |
| 5 | OpenAPI | `aadhar-lite.json` has wrong title | P3 | Engineering fix |
| 6 | OpenAPI | 14 localhost URLs in ekyc/esign examples | P3 | Engineering fix |
| 7 | OpenAPI | 5 paths use `<angle-bracket>` syntax | P3 | Engineering fix |
| 8 | Content | 1 empty `href=""` in revoke.mdx | P3 | Content fix |
| 9 | Content | 4 broken internal link targets (6 occurrences) | P3 | Add redirects or fix links |
| 10 | Content | 12 HTTP URLs in content (RFCs, examples) | P3 | Content fix |
| 11 | Legacy | 39 old redirects not carried forward | P3 | Add to docs.json |
| 12 | Legacy | 33 removed-product redirects | P3 | Optional tombstone redirects |

---

## Deployment Checklist

| Item | Status |
|------|--------|
| Content migrated (292 MDX files) | DONE |
| Custom components replaced (2,795 occurrences) | DONE |
| OpenAPI specs integrated (25 files) | DONE |
| Navigation configured (3 tabs, 25 groups, 209 pages) | DONE |
| Redirects configured (59, all verified) | DONE |
| Route shadowing (0 collisions) | DONE |
| Starter kit artifacts removed (17 files) | DONE |
| Section-index stubs cleaned (7 files) | DONE |
| Code fences balanced | DONE |
| Build succeeds | DONE |
| All pages load | DONE |

---

## GO / NO-GO Recommendation

### **GO**

The Setu documentation site is ready for deployment to Mintlify.

**Rationale:**
- Zero blocking issues across all 5 validation tracks
- 292 MDX files, 25 OpenAPI specs, 209 navigation pages — all verified
- 59 redirects — all returning HTTP 307 with correct destinations
- No custom components remaining — 100% Mintlify-native
- No parsing errors, no unbalanced tags, no route collisions
- Clean build with no errors
- All content renders correctly

**Post-launch P2 follow-up:**
- Add Mintlify `title:` frontmatter to 208 pages for SEO (bulk script)
- Monitor OpenAPI 3.1.0 rendering for 3 Insights specs

**Post-launch P3 follow-up:**
- Fix 1 HTTP image URL
- Add 39 legacy redirects for SEO continuity
- Coordinate with engineering on OpenAPI spec warnings
