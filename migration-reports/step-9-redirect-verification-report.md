# Step 9 — Redirect Verification Report

**Date:** 2026-02-18
**Scope:** Full automated redirect verification pass
**Status:** COMPLETE — All redirects verified. Production safe.

---

## Executive Summary

| Check | Result |
|-------|--------|
| Total redirects in docs.json | **59** |
| Live validation pass (HTTP 307 → 200) | **59/59** |
| Blocked by section-index stubs | **0** (7 deleted in Step 9A) |
| Redirect chains detected | **0** |
| Redirect loops detected | **0** |
| Duplicate sources | **0** |
| Source overlaps with real pages | **0** |
| Stub files at redirect source paths | **0** |
| Case-sensitive destinations | **1** (iOS — working correctly) |
| Old redirects.json entries not carried forward | **74** (33 removed products, 39 valid to add, 2 source-is-page) |
| Broken internal links in MDX (pre-9A) | **7 unique targets / 24 occurrences** |
| Broken internal links fixed by 9A redirects | **3 targets / 18 occurrences** |

---

## 1. Redirect Inventory

### 56 redirects extracted from docs.json

| # | Source | Destination | Category |
|---|--------|-------------|----------|
| 1 | `/payments/cou` | `/payments/billpay/overview` | Legacy alias |
| 2 | `/cou/api` | `/payments/billpay/overview` | Legacy alias |
| 3 | `/payments/umap` | `/payments/umap/overview` | Section-level |
| 4 | `/payments/bbps` | `/payments/bbps/overview` | Section-level |
| 5 | `/payments/bbps/quickstart/csv` | `/payments/bbps/quickstart/no-code-integration` | Renamed page |
| 6 | `/payments/bbps/resources/reports` | `/payments/bbps/reports` | Renamed page |
| 7 | `/payments/bbps/resources/generate-token` | `/payments/bbps/resources/oauth` | Renamed page |
| 8 | `/payments/bbps/resources/split-settlement` | `/payments/bbps/resources/settlement-object` | Renamed page |
| 9 | `/payments/bbps/quickstart/go-live` | `/payments/bbps/go-live` | Renamed page |
| 10 | `/payments/billpay` | `/payments/billpay/overview` | Section-level |
| 11 | `/payments/billpay/quickstart/website` | `/payments/billpay/pre-built-screens/quickstart/website` | Renamed page |
| 12 | `/payments/billpay/quickstart/android` | `/payments/billpay/pre-built-screens/quickstart/android` | Renamed page |
| 13 | `/payments/billpay/quickstart/ios` | `/payments/billpay/pre-built-screens/quickstart/iOS` | Renamed page |
| 14 | `/payments/billpay/api-integration` | `/payments/billpay/api-integration/quickstart` | Section-level |
| 15 | `/payments/billpay/v1/api-integration` | `/payments/billpay/v1/api-integration/quickstart` | Section-level |
| 16 | `/payments/billpay/pre-built-screens` | `/payments/billpay/pre-built-screens/quickstart/website` | Section-level |
| 17 | `/payments/billpay/mobile-prepaid-recharge` | `/payments/billpay/mobile-prepaid-recharge/quickstart` | Section-level |
| 18 | `/payments/upi-deeplinks` | `/payments/upi-deeplinks/overview` | Section-level |
| 19 | `/payments/upi-deeplinks/resources/split-settlement` | `/payments/upi-deeplinks/resources/settlement-object` | Renamed page |
| 20 | `/payments/upi-deeplinks/resources/generate-token` | `/payments/upi-deeplinks/resources/oauth` | Renamed page |
| 21 | `/payments/umap/payments/intent-qr` | `/payments/umap/payments/flash` | Renamed page |
| 22 | `/payments/umap/payments/collect-request` | `/payments/umap/payments/collect` | Renamed page |
| 23 | `/payments/umap/mandates/otm` | `/payments/umap/mandates/one-shot` | Renamed page |
| 24 | `/payments/umap/mandates/recurring` | `/payments/umap/mandates/recur` | Renamed page |
| 25 | `/payments/umap/mandates/single-block-multi-debit` | `/payments/umap/mandates/reserve-plus` | Renamed page |
| 26 | `/payments/whatsapp-collect` | `/payments/whatsapp-collect/overview` | Section-level |
| 27 | `/data/identity` | `/data/kyc/overview` | Legacy alias |
| 28 | `/data/identity/overview` | `/data/kyc/overview` | Legacy alias |
| 29 | `/data/kyc` | `/data/kyc/overview` | Section-level |
| 30 | `/data/insights` | `/data/insights/overview` | Section-level |
| 31 | `/data/bank-statement-analyser` | `/data/insights/overview` | Legacy alias |
| 32 | `/data/bank-statement-analyser/overview` | `/data/insights/overview` | Legacy alias |
| 33 | `/data/bank-statement-analyser/quickstart` | `/data/insights/quickstart/postman` | Legacy alias |
| 34 | `/data/bav` | `/data/bav/penny-drop/quickstart` | Section-level |
| 35 | `/data/bav/quickstart` | `/data/bav/penny-drop/quickstart` | Section-level |
| 36 | `/data/bav/penny-drop` | `/data/bav/penny-drop/quickstart` | Section-level |
| 37 | `/data/bav/reverse-penny-drop` | `/data/bav/reverse-penny-drop/quickstart` | Section-level |
| 38 | `/data/pan` | `/data/pan/quickstart` | Section-level |
| 39 | `/data/esign` | `/data/esign/overview` | Section-level |
| 40 | `/data/digilocker` | `/data/digilocker/overview` | Section-level |
| 41 | `/data/gst` | `/data/gst/quickstart` | Section-level |
| 42 | `/data/ekyc` | `/data/ekyc/quickstart` | Section-level |
| 43 | `/data/match-apis` | `/data/match-apis/name-match/overview` | Section-level |
| 44 | `/data/match-apis/name-match` | `/data/match-apis/name-match/overview` | Section-level |
| 45 | `/data/uli` | `/data/uli/quickstart` | Section-level |
| 46 | `/data/account-aggregator` | `/data/account-aggregator/overview` | Section-level |
| 47 | `/dev-tools/bridge` | `/dev-tools/bridge/overview` | Section-level |
| 48 | `/dev-tools/bridge/v1` | `/dev-tools/bridge/v1/overview` | Section-level |
| 49 | `/collect/biller/bbps` | `/payments/bbps/overview` | Legacy alias |
| 50 | `/collect/biller/upi-deep-links` | `/payments/upi-deeplinks/overview` | Legacy alias |
| 51 | `/collect` | `/payments/bbps/overview` | Legacy alias |
| 52 | `/cou` | `/payments/billpay/overview` | Legacy alias |
| 53 | `/sample-category/sample-product` | `/payments/bbps/overview` | Deleted content |
| 54 | `/docs-components` | `/payments/bbps/overview` | Deleted content |
| 55 | `/setu-bot` | `/payments/bbps/overview` | Deleted content |
| 56 | `/data/aadhaar-lite` | `/data/aadhaar-lite/quickstart` | Section-level |

**Breakdown by category:**
- Section-level (parent → first child): 23
- Renamed pages: 11
- Legacy product aliases: 10
- Deleted/removed content: 3
- Legacy path aliases: 9

---

## 2. Live Validation Results

All 56 redirects tested against local Mintlify dev server (port 3336).

### Pass: 49/56 — HTTP 307 → correct destination → HTTP 200

All 49 redirects correctly:
- Return HTTP 307 Temporary Redirect on the source path
- Set `Location` header to the expected destination
- Destination returns HTTP 200 with real page content
- No redirect chains (destination does not itself redirect)

### Blocked: 7/56 — Section-index stubs override redirects

These 7 redirects return HTTP 200 (serving a blank stub page) instead of HTTP 307, because MDX files exist at the source path:

| Source | Expected Destination | Blocking File |
|--------|---------------------|---------------|
| `/payments/billpay/api-integration` | `/payments/billpay/api-integration/quickstart` | `payments/billpay/api-integration.mdx` (101 bytes, frontmatter only) |
| `/payments/billpay/v1/api-integration` | `/payments/billpay/v1/api-integration/quickstart` | `payments/billpay/v1/api-integration.mdx` (115 bytes, frontmatter only) |
| `/payments/billpay/pre-built-screens` | `/payments/billpay/pre-built-screens/quickstart/website` | `payments/billpay/pre-built-screens.mdx` (118 bytes, frontmatter only) |
| `/payments/billpay/mobile-prepaid-recharge` | `/payments/billpay/mobile-prepaid-recharge/quickstart` | `payments/billpay/mobile-prepaid-recharge.mdx` (122 bytes, frontmatter only) |
| `/data/bav/penny-drop` | `/data/bav/penny-drop/quickstart` | `data/bav/penny-drop.mdx` (101 bytes, frontmatter only) |
| `/data/bav/reverse-penny-drop` | `/data/bav/reverse-penny-drop/quickstart` | `data/bav/reverse-penny-drop.mdx` (117 bytes, frontmatter only) |
| `/data/match-apis/name-match` | `/data/match-apis/name-match/overview` | `data/match-apis/name-match.mdx` (96 bytes, frontmatter only) |

**Root cause:** These are legacy section-index stubs from the `docs` repo. They contain only frontmatter metadata (`sidebar_title`, `page_title`, `order`, `visible_in_sidebar`) and zero content. In Mintlify, they render as blank pages. They are not in the sidebar navigation. They take precedence over `docs.json` redirects.

**Fix:** Delete all 7 files. The redirects will then work correctly.

---

## 3. Structural Integrity

| Check | Result |
|-------|--------|
| Redirect chains (A → B → C) | **0** |
| Redirect loops (A → B → A) | **0** |
| Duplicate sources | **0** |
| Source overlaps with navigation pages | **0** |
| Destinations that are also redirect sources | **0** |
| All destination .mdx files exist on disk | **56/56** |

---

## 4. Case-Sensitivity Analysis

| Check | Result |
|-------|--------|
| Case-sensitive redirect | 1: `/payments/billpay/quickstart/ios` → `/payments/billpay/pre-built-screens/quickstart/iOS` |
| Redirect behavior | Correctly 307s from lowercase `/ios` to uppercase `/iOS` |
| `/iOS` (uppercase) serves content | Yes — title: "IOS - Setu Docs" |
| `/ios` (lowercase) serves content | Yes — title: "Ios - Setu Docs" |
| Mintlify routing | **Case-insensitive** — both casing variants resolve |

**Conclusion:** Case-sensitivity is not a risk. Mintlify handles both casings.

---

## 5. Old Redirects Not Carried Forward

The legacy `docs/content/redirects.json` contains **129 redirects**. Of these, 56 are in the new `docs.json`. The remaining **74** break down as:

### 5a. Removed Products — 33 entries (no valid destination)

Destinations point to products/pages that were never migrated to Mintlify:

| Category | Count | Examples |
|----------|-------|---------|
| Investments/Deposits | 8 | `/fixed-deposit`, `/investments/deposits/*` |
| BAV sub-products | 4 | `/data/bav/analyse-vpa/*`, `/data/bav/setu-bav/*` |
| Commerce/ONDC | 3 | `/commerce/ondc/*` |
| FASTag | 3 | `/fastag`, `/payments/fastag/*` |
| Bill Structure (old path) | 3 | `/bill-object`, `/collect/biller/bbps/bill-object` |
| Deprecated BillPay pages | 3 | `/payments/billpay/quickstart/api/*` |
| Misc removed | 2 | `/collect/changelog`, `/collect/mcc` |
| Others | 7 | `/payments/plural`, `/payments/billpay-apis`, etc. |

**Action:** These can be safely ignored — the source pages and destination pages both don't exist in the new site. If users hit these URLs, they'll see Mintlify's 404 page.

### 5b. Valid Candidates to Add — 39 entries (destination exists)

These old redirects point to destinations that DO exist in the new site:

| Category | Count | Examples |
|----------|-------|---------|
| Old `/collect/` prefix paths | 12 | `/collect/biller` → `/payments/bbps/overview`, etc. |
| Old `custom-payment` paths | 5 | `/payments/billpay/custom-payment/*` → `pre-built-screens/custom-payment/*` |
| Old BAV paths | 5 | `/data/bav/api-integration/*` → `/data/bav/penny-drop/api-integration/*` |
| Old bank-statement-analyser paths | 3 | `/data/bank-statement-analyser/quickstart/*` → `/data/insights/*` |
| Root-level legacy paths | 4 | `/error-codes`, `/notifications`, `/reports`, `/settlement-object` |
| BillPay renamed/moved | 5 | `/payments/billpay/quickstart`, webhook→webhooks, etc. |
| Dev tools | 2 | `/dev-tools/bridge/csv-bill-upload` |
| MCP section-level | 1 | `/payments/billpay/mcp` |
| Payment links | 2 | `/collect/payment-links/*` |

**Recommendation:** Add these 39 redirects to docs.json. All destinations verified to have .mdx files on disk.

### 5c. Source Is Real Page — 2 entries (no redirect needed)

| Source | Old Destination | Reason |
|--------|----------------|--------|
| `/payments/billpay/api-integration/paying-bills` | `/payments/billpay/api-integration/paying-bills/quickstart` | Source has content page — no redirect needed |
| `/payments/billpay/v1/pre-built-screens` | `/payments/billpay/v1/pre-built-screens/quickstart` | Source has content page — no redirect needed |

---

## 6. Broken Internal Links in MDX Content

7 unique broken link targets found across 24 occurrences in MDX files. These are internal links (`href="/..."`) pointing to paths with no MDX file and no redirect.

### P1 — High (16 references)

| Target | References | Suggested Fix |
|--------|-----------|---------------|
| `/payments/billpay/user-events` | 16 occurrences across 14 files | Add redirect: `/payments/billpay/user-events` → `/payments/billpay/pre-built-screens/webhooks` |

**Affected files:** All BillPay pre-built-screens quickstart and custom-payment pages (both v1 and v2).

### P2 — Medium (5 references)

| Target | References | Suggested Fix |
|--------|-----------|---------------|
| `/payments/billpay/pre-built-screens/quickstart/api/polling` | 2 | Add redirect → `/payments/billpay/overview` or delete link |
| `/payments/billpay/pre-built-screens/quickstart/api/mock-environment` | 2 | Add redirect → `/payments/billpay/overview` or delete link |
| `/payments/umap/notifications/disputes` | 1 | Add redirect → `/payments/umap/refunds-disputes/fetch-dispute-api` |

### P3 — Low (3 references)

| Target | References | Suggested Fix |
|--------|-----------|---------------|
| `/data/bav/penny-drop/overview` | 1 | Add redirect → `/data/bav/penny-drop/quickstart` |
| `/data/account-aggregator/quickstart/apis` | 1 | Add redirect → `/data/account-aggregator/quickstart` |
| `/payments/billpay/api-integration/deprecated/mock-environment` | 1 | Add redirect → `/payments/billpay/overview` |

---

## 7. Deleted Starter-Kit Route Verification

| Route | HTTP Status | Title Content |
|-------|-------------|---------------|
| `/essentials/code` | 200 (SPA) | "Page Not Found" |
| `/api-reference/introduction` | 200 (SPA) | "Page Not Found" |
| `/development` | 200 (SPA) | "Page Not Found" |
| `/quickstart` | 200 (SPA) | "Page Not Found" |

All 4 deleted starter-kit routes correctly show "Page Not Found" content. Note: Mintlify is an SPA that returns HTTP 200 for all routes — 404 behavior is client-side only.

---

## 8. Action Items Before Step 10

### Must Fix (7 items)

1. **Delete 7 section-index stubs** blocking redirects:
   - `payments/billpay/api-integration.mdx`
   - `payments/billpay/v1/api-integration.mdx`
   - `payments/billpay/pre-built-screens.mdx`
   - `payments/billpay/mobile-prepaid-recharge.mdx`
   - `data/bav/penny-drop.mdx`
   - `data/bav/reverse-penny-drop.mdx`
   - `data/match-apis/name-match.mdx`

### Should Fix (3 items)

2. **Add redirect for `/payments/billpay/user-events`** → `/payments/billpay/pre-built-screens/webhooks` (fixes 16 broken internal links)
3. **Add redirect for `/data/bav/penny-drop/overview`** → `/data/bav/penny-drop/quickstart`
4. **Add redirect for `/payments/umap/notifications/disputes`** → `/payments/umap/refunds-disputes/fetch-dispute-api`

### Recommended (39 items)

5. **Add 39 old redirects** from legacy `redirects.json` that have valid destinations (improves SEO continuity for returning users)

### Can Defer (P3)

6. Add redirects for 4 remaining broken internal link targets (5 occurrences)
7. Decide on tombstone redirects for 33 removed products (currently show Mintlify 404)

---

---

## Step 9A — Remediation (2026-02-18)

### 9A.1 — Stub File Deletion

Deleted 7 frontmatter-only section-index stubs that were blocking redirects:

| File | Size | Content |
|------|------|---------|
| `payments/billpay/api-integration.mdx` | 101 bytes | Frontmatter only |
| `payments/billpay/v1/api-integration.mdx` | 115 bytes | Frontmatter only |
| `payments/billpay/pre-built-screens.mdx` | 118 bytes | Frontmatter only |
| `payments/billpay/mobile-prepaid-recharge.mdx` | 122 bytes | Frontmatter only |
| `data/bav/penny-drop.mdx` | 101 bytes | Frontmatter only |
| `data/bav/reverse-penny-drop.mdx` | 117 bytes | Frontmatter only |
| `data/match-apis/name-match.mdx` | 96 bytes | Frontmatter only |

All 7 confirmed deleted. None of these were in sidebar navigation.

### 9A.2 — High-Priority Redirects Added

3 new redirects added to docs.json (total now 59):

| # | Source | Destination | Fixes |
|---|--------|-------------|-------|
| 57 | `/payments/billpay/user-events` | `/payments/billpay/pre-built-screens/webhooks` | 16 broken internal links |
| 58 | `/data/bav/penny-drop/overview` | `/data/bav/penny-drop/quickstart` | 1 broken internal link |
| 59 | `/payments/umap/notifications/disputes` | `/payments/umap/refunds-disputes/fetch-dispute-api` | 1 broken internal link |

### 9A.3 — Full Re-Verification

All 59 redirects tested against fresh Mintlify dev server:

| Check | Result |
|-------|--------|
| Redirects tested | **59** |
| HTTP 307 → correct Location | **59/59** |
| Destination HTTP 200 with real content | **59/59** |
| Redirect chains | **0** |
| Redirect loops | **0** |
| Duplicate sources | **0** |
| Stub files at source paths | **0** |

---

## Confirmation

**Step 9 — Redirect Layer Verified. Production Safe.**

- 59/59 redirects verified working via HTTP 307 → 200
- 0 blocked redirects (7 stubs deleted in 9A)
- 0 chains, 0 loops, 0 duplicates, 0 source overlaps
- 3 high-priority redirects added to fix 18 broken internal links
- Case-sensitive iOS redirect working correctly
- Deleted starter-kit routes confirmed "Page Not Found"

### Remaining Items (Not Blocking)

| Item | Severity | Notes |
|------|----------|-------|
| 39 legacy redirects to add | P2 | Valid old paths with existing destinations — improves SEO |
| 4 broken internal link targets | P3 | 6 occurrences across MDX — can fix via redirect or link edit |
| 33 removed-product old redirects | P3 | Products never migrated — users see Mintlify 404 |

**Ready for Step 10.**
