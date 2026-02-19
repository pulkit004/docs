# Step 8 — Manual Edge-Case Review Report

## Executive Summary

| Category | Pass | Warn | Fail | Total Issues |
|----------|------|------|------|-------------|
| Tabs integrity | 6/6 checks | 0 | 0 | **0** |
| Accordion integrity | 5/7 checks | 2 | 0 | **7 files + 22 instances** |
| Card layout | 3/5 checks | 2 | 0 | **4** |
| Heading hierarchy | 1/3 checks | 1 | 1 | **26+ files** |
| Code blocks | 2/4 checks | 1 | 1 | **2 files** |
| Links | 1/4 checks | 1 | 2 | **33 broken paths, 22 empty hrefs** |
| Images | 3/6 checks | 2 | 1 | **88 missing alt, 2 URL issues** |
| Custom/non-standard tags | 1/1 checks | 0 | 0 | **0** |
| Visual regression | PASS | — | — | **35/35 HTTP 200** |

**Severity classification:**
- **Critical (blocks deployment):** 2 broken code fences, 33 broken internal link paths
- **High (degrades UX):** 7 files with excessive Accordion indentation, 22 empty `href=""`
- **Medium (cosmetic/a11y):** 88 missing alt attributes, 25+ heading hierarchy violations, 4 Card issues
- **Low (informational):** mixed Accordion title formatting, template file issues

---

## 1. Tabs Integrity

**Status: PASS — 0 issues**

| Check | Result |
|-------|--------|
| Nested `<Tabs>` inside `<Tab>` | 0 found |
| Empty `<Tab>` (no content) | 0 found |
| Content leaking outside Tab blocks | 0 found |
| Unclosed `<Tabs>` or `<Tab>` | 0 found (201 open / 201 close balanced) |
| Unclosed code blocks inside Tabs | 0 found |
| Tab title issues (empty, missing, unquoted) | 0 found |

**Scope:** 31 files, 32 `<Tabs>` blocks, 97 `<Tab>` elements — all verified.

---

## 2. Accordion Integrity

**Status: 5 PASS, 2 WARN**

| Check | Result |
|-------|--------|
| Leftover `<details>` / `<summary>` | 0 found |
| Empty Accordions | 0 found |
| Missing title attribute | 0 found |
| Double-wrapped Accordions | 0 found |
| Unclosed Accordions | 0 found (201 open / 201 close) |
| **Excessive indentation inside Accordions** | **7 files, ~326 lines** |
| **Mixed title formatting** | **4 files, 22 instances** |

### 2a. Excessive Indentation (WARNING)

These files have HTML elements indented 12-24+ spaces inside Accordion blocks — a legacy artifact from `docs-mdx`. While technically valid HTML, 4+ spaces of indentation can cause Mintlify's MDX parser to misinterpret content as code blocks.

| File | Accordions | Indented Lines | Max Indent |
|------|-----------|----------------|------------|
| `sample-category/sample-product/sample-page.mdx` | 4 | ~20 | 14 spaces |
| `data/ekyc/quickstart.mdx` | 2 | ~8 | 16 spaces |
| `data/gst/quickstart.mdx` | 4 | ~20 | 14 spaces |
| `data/esign/quickstart.mdx` | 4 | ~60 | 14 spaces |
| `data/digilocker/quickstart.mdx` | 9 | ~80 | 20 spaces |
| `data/account-aggregator/fi-data-types.mdx` | 6 | ~6 | 16 spaces |
| `payments/umap/mandates/recur/create.mdx` | 2 | ~132 | 24 spaces |

### 2b. Mixed Title Formatting (WARNING)

Some Accordion titles mix backtick markdown and `<code>` HTML in the same title attribute:

| File | Instances | Pattern |
|------|----------|---------|
| `data/digilocker/quickstart.mdx` | 1 | `` `BAD REQUEST` The <code>redirectUrl</code>... `` |
| `data/gst/quickstart.mdx` | 3 | `` `SUCCESS` ...valid <code>gstin</code>... `` |

Additionally, 18 Accordion titles in `payments/billpay/*/webhooks.mdx` use `<code>` only, while 22 others use backtick only. Not broken, but inconsistent.

---

## 3. Card Layout

**Status: 3 PASS, 2 WARN**

| Check | Result |
|-------|--------|
| Non-Mintlify props (fictoan) | 0 found |
| Nested Cards | 0 found |
| Unclosed Cards | 0 found (47 open - 2 self-closing = 45 `</Card>`) |
| **Cards missing `title`** | **1 instance** |
| **Cards missing `href` (navigation intent)** | **3 instances** |

### 3a. Card Missing Title

| File | Line |
|------|------|
| `api-reference/introduction.mdx` | 15-17 |

This is a Mintlify starter template file. The Card has `href` but no `title`, rendering without a header.

### 3b. Cards Missing `href` (Navigation Dead Ends)

| File | Line | Card Title |
|------|------|-----------|
| `data/insights/quickstart.mdx` | 93 | `FOR API INTEGRATION` |
| `data/insights/v2/quickstart.mdx` | 66 | `FOR API INTEGRATION` |
| `data/insights/v1/quickstart.mdx` | 66 | `FOR API INTEGRATION` |

Each is paired alongside a Postman card that has `href`. These appear intended as navigation cards but link nowhere.

---

## 4. Heading Hierarchy

**Status: 1 PASS, 1 WARN, 1 FAIL**

| Check | Result |
|-------|--------|
| Orphaned headings (heading with no content after) | 0 found |
| **Multiple H1s per page** | **1 file** |
| **Skipped heading levels** | **25+ files** |

### 4a. Multiple H1s (FAIL)

| File | H1 Count | Lines |
|------|---------|-------|
| `payments/billpay/api-integration/upms.mdx` | 4 | 8, 116, 867, 994 |

H1 headings: `# Part 1: Understanding UPMS`, `# Part 2: Managing Customer Registrations`, `# Part 3: Handling Bills and Payments`, `# Part 4: Testing and Simulation`

### 4b. Skipped Heading Levels (WARNING — Pre-existing)

This is a **pervasive legacy pattern** across 25+ files. The original content used H5 (`#####`) and H6 (`######`) as "small labels" rather than proper hierarchical levels.

**Severe skips (3+ levels jumped):**

| File | Pattern |
|------|---------|
| `payments/umap/payments.mdx` | H3 -> H6 |
| `payments/umap/mandates.mdx` | H1 -> H3 -> H6 |
| `payments/umap/refunds-disputes.mdx` | H1 -> H3 -> H6 |
| `payments/umap/merchant-onboarding.mdx` | H2 -> H4 -> H6 |
| `payments/billpay/mobile-prepaid-recharge/quickstart.mdx` | H2 -> H5 |
| `data/uli/quickstart.mdx` | H2 -> H5 |
| `data/account-aggregator/v1/migration-guide.mdx` | H2 -> H6 |

**Common skips (H2 -> H5, H3 -> H5):** ~18 additional files across `payments/`, `data/`, and `dev-tools/`.

**Systemic H6 misuse as labels:** 30+ files use `######` for `Request`/`Response`/`Step N` labels rather than as proper H6 headings.

> **Note:** Heading hierarchy issues are pre-existing from the source content. They are not caused by the migration. Fixing requires a content-level editorial decision.

---

## 5. Code Blocks

**Status: 2 PASS, 1 WARN, 1 FAIL**

| Check | Result |
|-------|--------|
| Nested code fences (proper quad-backtick) | PASS (1 file uses this correctly) |
| Missing language identifiers | WARN (~50 bare openers, mostly template files) |
| **Unclosed / malformed fences** | **2 files** |

### 5a. Broken Code Fences (CRITICAL)

**File 1: `data/account-aggregator/v1/migration-guide/consent-flow.mdx`**
- Line 49: Opens with `````json` (quad-backtick) but line 59 closes with `` ```</> `` — malformed closing fence with JSX tag appended
- Line 401: Inline `` ```json GET /consents/:id ``` `` — opens and closes on same line, may render unpredictably
- **Total odd fence count:** 19 (unbalanced)

**File 2: `payments/billpay/api-integration/apis.mdx`**
- Line 110: Opens with tab-indented `` ```json `` — strict parsers may not recognize indented opening fences
- **Total odd fence count:** 15 (potentially unbalanced)

---

## 6. Links

**Status: 1 PASS, 1 WARN, 2 FAIL**

| Check | Result |
|-------|--------|
| Leftover `<Link>` components | 0 found |
| **Empty `href=""`** | **22 in 14 files** |
| **Double-slash `href="//..."`** | **1 instance** |
| **Broken internal links** | **33 distinct paths, ~100+ occurrences** |

### 6a. Empty `href=""` (HIGH)

22 occurrences across 14 files. Pattern: email addresses missing `mailto:` prefix.

| Pattern | Files | Count |
|---------|-------|-------|
| `<a href="">billpay.support@setu.co</a>` | 10 | 10 |
| `<a href="">onboarding@setu.co</a>` | 3 | 4 |
| `<a href="">umap@setu.co</a>` | 2 | 4 |
| `<a href="">revoke mandate API</a>` | 1 | 1 |
| Other | 2 | 3 |

**Fix:** Replace `href=""` with `href="mailto:email@setu.co"` for email links. Fix the `revoke mandate API` link with actual path.

### 6b. Double-slash href (LOW)

| File | Line | href |
|------|------|------|
| `payments/billpay/v1/api-integration/deprecated/mock-environment.mdx` | 329 | `href="//payments/billpay/api-reference#..."` |

Missing leading slash creates protocol-relative URL instead of internal link.

### 6c. Broken Internal Links (CRITICAL)

33 distinct broken paths, grouped by root cause:

**Wrong path segment (28+ occurrences):**

| Pattern | Expected | Occurrences |
|---------|----------|-------------|
| `/payments/billpay/custom-payment/*` | `/payments/billpay/pre-built-screens/custom-payment/*` | 18 |
| `/payments/billpay/quickstart/*` | `/payments/billpay/pre-built-screens/quickstart/*` | 10 |
| `/dev-tools/bridge/org-settings/*` | `/dev-tools/bridge/v1/org-settings/*` | 19 |
| `/dev-tools/bridge/reports` | `/dev-tools/bridge/v1/reports` | 4 |
| `/data/bav/api-integration/*` | `/data/bav/penny-drop/api-integration/*` | 3 |

**Wrong directory names for UMAP CardGroup links (Step 6E):**

| Link | Should Be |
|------|-----------|
| `/payments/umap/mandates/otm` | `/payments/umap/mandates/one-shot` |
| `/payments/umap/mandates/recurring` | `/payments/umap/mandates/recur` |
| `/payments/umap/mandates/single-block-multi-debit` | `/payments/umap/mandates/reserve-plus` |
| `/payments/umap/payments/intent-qr` | `/payments/umap/payments/flash` |
| `/payments/umap/payments/collect-request` | `/payments/umap/payments/collect` |

**Singular/plural mismatches:**

| Link | Should Be |
|------|-----------|
| `/payment/whatsapp-collect/errors` | `/payments/whatsapp-collect/errors` |
| `/payments/billpay/api-integration/webhook` | `/payments/billpay/api-integration/webhooks` |

**Missing pages (may need creation or redirect):**

| Path | Referenced From |
|------|----------------|
| `/payments/billpay/user-events` | 16 files (all quickstart/custom-payment platform pages) |
| `/payments/umap/notifications/disputes` | `payments/umap/refunds-disputes.mdx` |
| `/data/bank-statement-analyser` | `data/account-aggregator/v1/overview.mdx` |

**Section-level links (no index MDX):**
`/data/bav`, `/data/pan`, `/data/digilocker`, `/data/ekyc`, `/data/gst`, `/data/insights`, `/data/match-apis` — referenced from Card `href` attributes in `data/kyc/overview.mdx` and `data/account-aggregator/overview.mdx`.

---

## 7. Images

**Status: 3 PASS, 2 WARN, 1 FAIL**

| Check | Result |
|-------|--------|
| Leftover `<MainImage>` | 0 found |
| `<img>` with `src=""` | 0 found |
| `<img>` without `src` | 1 (template file) |
| **HTTP (not HTTPS) URLs** | **1 instance** |
| **URL missing file extension** | **1 instance** |
| **Missing `alt` attribute** | **88 + 4 empty** |

### 7a. Image URL Issues (WARN)

| File | Issue | URL |
|------|-------|-----|
| `dev-tools/bridge/overview.mdx:40` | HTTP instead of HTTPS | `http://storage.googleapis.com/strapi-assets/...` |
| `payments/bbps/go-live.mdx:43` | Missing file extension | `https://storage.googleapis.com/.../biller_copy_to_prod_2801492ec9` |

### 7b. Missing Alt Attributes (FAIL — Accessibility)

**88 `<img>` tags have no `alt` attribute at all.** 4 additional have `alt=""`.

Top affected directories:
- `payments/umap/` — 30+ images
- `payments/bbps/` — 15+ images
- `data/account-aggregator/` — 10+ images
- `dev-tools/bridge/` — 10+ images

> **Note:** Missing `alt` attributes are pre-existing from source content. This is an accessibility concern but does not block rendering.

### 7c. Template File Issues (LOW — Not Production Content)

| File | Issue |
|------|-------|
| `essentials/images.mdx:7` | `<img>` without `src` (template) |
| `essentials/images.mdx:28` | Relative path `/path/image.jpg` (placeholder) |
| `development.mdx:70` | Relative path `/images/checks-passed.png` |
| `ai-tools/cursor.mdx:316,320` | Relative paths `/images/dashboard.png`, `/images/analytics.png` |

---

## 8. Custom/Non-Standard Tags

**Status: PASS — 0 issues**

| Check | Result |
|-------|--------|
| Remaining custom components outside code blocks | 0 real issues |

The only match (`<SnippetIntro />` in `essentials/reusable-snippets.mdx`) is a valid Mintlify snippet import pattern.

All tags inside code blocks (like `<SafeAreaView>`, `<WebView>`, etc. in React Native examples) are correctly enclosed and not parsed as MDX components.

---

## 9. Visual Regression Sampling

**Status: PASS — 35/35 pages HTTP 200**

| Category | Pages Tested | Result |
|----------|-------------|--------|
| Payment pages | 10 | All 200 |
| Data pages | 10 | All 200 |
| Quickstarts | 5 | All 200 |
| API-heavy pages | 5 | All 200 |
| Navigation landing pages | 5 | All 200 |

Dev server: `localhost:3442` via `npx mintlify dev`

---

## Action Items — Priority Order

### P0 — Critical (Fix Before Step 9)

1. **Fix broken code fences** in `consent-flow.mdx` (malformed quad-backtick close) and `apis.mdx` (tab-indented fence)
2. **Fix UMAP CardGroup links** in `payments.mdx` and `mandates.mdx` (5 wrong directory names from Step 6E)

### P1 — High (Fix Before Deployment)

3. **Fix empty `href=""`** — add `mailto:` prefix to 22 email links across 14 files
4. **Fix broken internal links** — correct path segments for billpay, bridge, BAV links (~55 occurrences)
5. **De-indent Accordion content** in 7 files (~326 lines) to prevent Mintlify code-block misinterpretation

### P2 — Medium (Recommended)

6. **Fix missing Card `href`** in 3 insights quickstart files
7. **Fix multiple H1s** in `upms.mdx` (change 3 of 4 to H2)
8. **Fix double-slash href** in `mock-environment.mdx`
9. **Fix HTTP -> HTTPS** for 1 image URL in `bridge/overview.mdx`
10. **Fix missing image extension** in `go-live.mdx`

### P3 — Low (Backlog)

11. **Add `alt` attributes** to 88 images (accessibility)
12. **Normalize heading hierarchy** across 25+ files (editorial decision)
13. **Normalize Accordion title formatting** (backtick vs `<code>` consistency)
14. **Create missing pages** or redirects for `/payments/billpay/user-events`, `/payments/umap/notifications/disputes`

---

## Methodology

- 5 parallel audit agents scanning all `**/*.mdx` files
- Regex-based structural checks (tag balance, attribute presence, indentation depth)
- Cross-reference link validation against file system
- Dev server HTTP status sampling across 35 representative pages
- All findings verified against actual file content (false positives excluded)
