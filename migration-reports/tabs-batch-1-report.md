# Tabs Batch 1 — Conversion Report

## Summary

**Batch 1 converts `#### heading` patterns to Mintlify `<Tabs>/<Tab>` in 10 UMAP notification files.**

| Metric | Value |
|--------|-------|
| Files converted | **10** |
| Total tabs created | **30** |
| Parsing errors from batch | **0** |
| Dev server validation | **All 10 files HTTP 200** |

## Files Converted

| # | File | Tabs | Tab Titles |
|---|------|------|------------|
| 1 | `payments/umap/notifications/mandates/create.mdx` | 3 | Mandate creation initiated / successful / failed |
| 2 | `payments/umap/notifications/mandates/execute.mdx` | 3 | Mandate execution initiated / successful / failed |
| 3 | `payments/umap/notifications/mandates/notify.mdx` | 3 | Mandate pre-debit notification initiated / successful / failed |
| 4 | `payments/umap/notifications/mandates/pause.mdx` | 3 | Mandate pause initiated / successful / failed |
| 5 | `payments/umap/notifications/mandates/revoke.mdx` | 3 | Mandate revoke initiated / successful / failed |
| 6 | `payments/umap/notifications/mandates/unpause.mdx` | 3 | Mandate unpause initiated / successful / failed |
| 7 | `payments/umap/notifications/mandates/update.mdx` | 3 | Mandate update initiated / successful / failed |
| 8 | `payments/umap/notifications/payments.mdx` | 4 | payment.initiated / pending / success / failed |
| 9 | `payments/umap/notifications/refunds.mdx` | 2 | Refund pending / successful |
| 10 | `payments/umap/notifications/customer-vpa-verification.mdx` | 3 | VPA is valid / invalid / verification failed |

## Conversion Pattern Applied

**Before:**
```
#### Tab Label
  Content (HTML, code blocks, etc.)

#### Next Tab Label
  Content...
```

**After:**
```
<Tabs>
  <Tab title="Tab Label">
    Content...
  </Tab>
  <Tab title="Next Tab Label">
    Content...
  </Tab>
</Tabs>
```

## Script

`scripts/convert-tabs-batch1.js` — Node.js script that:
1. Reads each file
2. Tracks code fences to avoid false `####` matches
3. Finds all `#### ` headings outside code fences
4. Inserts `<Tabs>` before first heading
5. Replaces `#### heading` with `<Tab title="heading">`
6. Inserts `</Tab>` before each subsequent tab and after last tab content
7. Closes with `</Tabs>`

## Validation

### Mintlify Dev Server (`npx mintlify dev --port 3434`)
- All 10 converted files return HTTP 200
- No parsing errors related to batch 1 files
- 8 pre-existing parsing errors in other files (not related to this batch)

### Pre-existing errors (not from batch 1)
| File | Error |
|------|-------|
| `data/account-aggregator/api-integration/data-apis.mdx` | Expected closing `<p>` |
| `data/account-aggregator/v1/api-integration/data-apis.mdx` | Expected closing `<p>` |
| `payments/billpay/api-integration/upms.mdx` | Expected closing `<details>` |
| `payments/umap/mandates/one-shot/create.mdx` | Expected closing `<a>` |
| `payments/umap/mandates/recur/check-status.mdx` | Expected closing `<a>` |
| `payments/umap/mandates/recur/create.mdx` | Expected closing `<a>` |
| `payments/umap/mandates/reserve/create.mdx` | Expected closing `<a>` |
| `payments/umap/mandates/reserve-plus/check-status.mdx` | Expected closing `<a>` |

## Remaining Tabs Work

Of the original 58 files with `<Tabs>` usage (from the source `docs` repo), this batch covers 10 files. The remaining 48 files will be addressed in subsequent batches, starting with the next most consistent patterns.

## Content Verification Checklist

- [x] Intro content before tabs preserved
- [x] All tab labels correct (match original `####` headings)
- [x] Code blocks inside tabs rendered properly
- [x] HTML content (ul, li, code, p) inside tabs preserved
- [x] Multiple JSON blocks per tab preserved (create.mdx has 2 per tab)
- [x] No nested `<Tabs>` accidentally created
- [x] Frontmatter untouched
