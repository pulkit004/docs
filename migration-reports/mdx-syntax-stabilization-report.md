# Phase 3 — Step 5A: MDX Syntax Stabilization Report

## Problem Statement

After the Phase 3 Step 5 automated MDX transform (2,209 component replacements), Mintlify's dev server failed with:

```
Could not parse expression with acorn
```

The root cause: the JSX expression syntax from `<Tabs tabs={[...]} />`, `<NextPage info={{...}} />`, and other component teardowns left behind structural characters (braces, fragments, orphan props) that Mintlify's MDX parser (acorn-based) cannot parse.

---

## Diagnostic Scan

### Scanner: `scripts/check-mdx-syntax.js`

Custom pattern-based scanner detecting 8 categories of MDX syntax issues. Key fix during this phase: the scanner's code fence tracking was updated to use `trimmed.match(/^```/)` instead of `line.match(/^```/)` to correctly handle indented code fences.

### Initial Scan Results (Before Fixes)

| Category | Count | Root Cause |
|----------|-------|------------|
| DANGLING_BRACE | 866 | Lone `{`, `}`, `),`, `},` from Tabs/NextPage teardown |
| JSX_FRAGMENT | 375 | `<>` and `</>` from JSX fragment wrappers in Tabs content |
| ORPHAN_PROP | 372 | `key="..."`, `label="..."`, props from component attributes |
| UNCLOSED_CODE_FENCE | 15 | Template literal conversion edge cases |
| FICTOAN_PROP | 13 | `desktopSpan`, `mobileSpan` from Row/Portion |
| IMPORT_STATEMENT | 1 | Residual import line |
| TEMPLATE_LITERAL_REMNANT | 1 | `{`...`}` pattern |

**Total: 1,643 issues across 149 files**

---

## Fix Scripts Applied

### Pass 1: `scripts/fix-mdx-syntax.js` (v1)

**Strategy:** State-machine approach with Tabs block tracking.

| Rule | Description |
|------|-------------|
| Tabs block detection | Track `<Tabs` → `tabs={[` → `]}` state |
| JSX fragment removal | Remove `<>`, `</>` |
| Tabs attribute removal | Remove `key:`, `label:` → heading, `content: (` |
| Structural character removal | Remove `{`, `}`, `)`, `/>` when inside Tabs state |
| Code fence repair | Close unclosed fences |

**Result: 807 fixes across 158 files**

Re-scan showed 1,141 remaining (conservative approach missed many patterns outside explicit Tabs blocks).

### Pass 2: `scripts/fix-mdx-syntax-v2.js` (v2)

**Strategy:** Aggressive unconditional removal. Key insight: a lone `{`, `}`, `)`, `),`, `},`, `<>`, `</>`, `/>`, `]}`, or `]}/>` on a line by itself OUTSIDE a code fence is NEVER valid MDX.

| Rule | Description |
|------|-------------|
| Structural chars | Remove ALL lone `{`, `}`, `},`, `)`, `),`, `<>`, `</>`, `/>`, `]}`, `]}/>` |
| Tabs remnants | Remove `<Tabs`, `tabs={[` lines |
| Key props | Remove `key: "..."` lines |
| Label props → headings | Convert `label: "..."` → `#### heading` |
| Content wrappers | Remove `content: (` |
| Row/Portion tags | Remove `<Row>`, `</Row>`, `<Portion ...>`, `</Portion>` |
| Fictoan props | Remove `desktopSpan`, `tabletLandscapeSpan`, etc. |
| Generic orphan props | Remove standalone `prop="value"` lines (< 60 chars) |
| Import statements | Remove `import ... from ...` |
| Template literal remnants | Remove `{`...`}` |
| JSX whitespace | Clean `{" "}` expressions |
| className props | Strip `className="..."` from HTML tags |
| Blank line collapse | Collapse 4+ blank lines to 2 |

**Result: 892 fixes across 131 files**

### Pass 3: Manual Targeted Fixes

| File | Fix | Count |
|------|-----|-------|
| `payments/billpay/api-integration/apis.mdx` | Escape `{upmsRegistrationRefID}` → `\{upmsRegistrationRefID\}` | 3 |
| `payments/upi-deeplinks/quickstart.mdx` | Escape `{your \`billerBillID\`}` → `\{your \`billerBillID\`\}` | 1 |

**Result: 4 fixes across 2 files**

### Pass 4: `scripts/fix-unclosed-img.js`

**Problem:** The v2 script removed standalone `/>` lines, which included legitimate closings for multi-line `<img>` and `<MainImage>` tags. This left 88 unclosed JSX self-closing elements.

**Strategy:** Find multi-line `<img`/`<MainImage` tags and append `/>` after the last attribute line.

**Result: 91 fixes across 56 files**

---

## Final State

### Scanner Results After All Fixes

| Category | Count | Status |
|----------|-------|--------|
| DANGLING_BRACE | 0 | Resolved |
| JSX_FRAGMENT | 0 | Resolved |
| ORPHAN_PROP | 0 | Resolved |
| UNCLOSED_CODE_FENCE | 0 | Resolved |
| FICTOAN_PROP | 0 | Resolved |
| IMPORT_STATEMENT | 0 | Resolved |
| TEMPLATE_LITERAL_REMNANT | 0 | Resolved |
| UNESCAPED_BRACE (real) | 0 | Resolved |
| UNESCAPED_BRACE (false positive) | 27 | Not issues — see below |

**Genuine issues remaining: 0**

### False Positives Explained (27)

| Source | Count | Why Not an Issue |
|--------|-------|-----------------|
| `ai-tools/cursor.mdx` | 9 | Code inside indented fences within `<CodeGroup>`/`<Accordion>` — valid Mintlify syntax |
| `essentials/code.mdx` | 2 | Nested code fences (4-backtick wrapping 3-backtick) — valid CommonMark |
| `essentials/images.mdx` | 2 | `style={{...}}` — valid JSX props |
| `api-reference/endpoint/delete.mdx` | 1 | Frontmatter `openapi:` field — not prose |
| Various Setu files | 8 | `style={{...}}` on `<img>`/`<span>` elements — valid JSX |
| `payments/billpay/api-integration/apis.mdx` | 3 | Already escaped with `\{...\}` — scanner doesn't check escaping |
| `payments/upi-deeplinks/quickstart.mdx` | 1 | Already escaped with `\{...\}` — scanner doesn't check escaping |
| `data/account-aggregator/v1/quickstart-v1.mdx` | 1 | `style={{...}}` inside `<span>` — valid JSX |

---

## Cumulative Fix Summary

| Pass | Script | Fixes | Files |
|------|--------|-------|-------|
| 1 | `fix-mdx-syntax.js` (v1) | 807 | 158 |
| 2 | `fix-mdx-syntax-v2.js` (v2) | 892 | 131 |
| 3 | Manual escaping | 4 | 2 |
| 4 | `fix-unclosed-img.js` | 91 | 56 |
| 5 | `fix-mdx-syntax-v3.js` | 193 | 40 |
| 6 | `fix-indented-fences.js` | 546 | 66 |
| 7 | Manual (upms.mdx Card de-indent, android.mdx code fence) | 2 | 2 |
| **Total** | | **2,535** | **~220 unique** |

Combined with Step 5 transforms (2,209), the total automated transformations across Phase 3 are **4,744**.

### Pass 5: `scripts/fix-mdx-syntax-v3.js`

Fixes for 35 Mintlify dev server parsing errors:

| Rule | Description | Count |
|------|-------------|-------|
| `></Tabs>` remnants | Remove leftover partial Tabs closing tags | ~15 |
| `<a href="..."` missing `>` | Re-close anchor tags where `target="_blank">` was removed | ~5 |
| `<Portion>` / `</Portion>` | Remove remaining fictoan layout tags (multi-line variants) | ~3 |
| Inline `<>` fragments | Remove JSX fragments at start of content lines | ~2 |
| `<a\n>` patterns | Join broken multi-line anchor tags | ~5 |
| `></img>` duplicates | Remove duplicate closing after self-close | ~1 |
| `<Button>` blocks | Remove non-Mintlify Button component blocks | ~many |
| `<SDKs />` component | Remove non-Mintlify component references | ~1 |

### Pass 6: `scripts/fix-indented-fences.js`

546 code fences had 4+ spaces of leading whitespace (from Tabs content teardown). CommonMark only allows 0-3 spaces before code fences. All de-indented to 0 spaces.

### Pass 7: Manual fixes

| File | Fix |
|------|-----|
| `payments/billpay/api-integration/upms.mdx` | De-indented `<Card><details>` blocks from list item context to document root |
| `payments/billpay/pre-built-screens/custom-payment/android.mdx` | De-indented code fence from 4 spaces to 0 |

---

## Remaining Work for Step 6

The following items are NOT syntax errors but are deferred to Step 6 (Semi-Manual Component Migration):

1. **`<MainImage>` tags (~40 instances)** — Currently valid self-closing JSX but not a Mintlify component. Need conversion to `<img>` or `<Frame>`.

2. **`<Card>` tags with non-standard props** — `padding="nano"` / `shape="rounded"` are not Mintlify Card props. Tags parse but won't render correctly.

3. **Tabs content restructuring** — The Tabs JSX was torn down; content is now inline with `#### heading` separators. Full Mintlify `<Tabs>`/`<Tab>` restructuring is a Step 6 task.

4. **`<details>`/`<summary>` blocks** — Present in some files, may need `<Accordion>` conversion.

5. **`<a>` tags without `href`** — Some anchor tags lost their `href` during prop removal. Content is accessible but not linked.

---

## Verification Method

To verify MDX syntax stability:
```bash
# Run Mintlify dev server
npx mintlify dev
```

All 35 parsing errors reported by the Mintlify dev server have been addressed across passes 5-7.
