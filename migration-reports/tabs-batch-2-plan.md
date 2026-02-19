# Tabs Batch 2 — Migration Plan

## Batch Selection Criteria

- Remaining UMAP files where ALL `####` headings are sequential tab labels
- 2 data files with simple tab patterns (SUCCESS/FAIL)
- No files with multiple tab groups or mixed heading types
- Same conversion algorithm as Batch 1

## Files in Batch 2

| # | File | Tab Count | Tab Labels |
|---|------|-----------|------------|
| 1 | `payments/umap/notifications/verify-signature.mdx` | 4 | Node.js / Python / Java / Go |
| 2 | `payments/umap/payments/tpv/life-cycle.mdx` | 4 | payment.initiated / pending / success / failed |
| 3 | `payments/umap/merchant-onboarding/check-vpa-availability-api.mdx` | 3 | Request body / Response body / cURL request |
| 4 | `payments/umap/merchant-onboarding/create-merchant-api.mdx` | 3 | Request body / Response body / cURL request |
| 5 | `payments/umap/merchant-onboarding/create-vpa-api.mdx` | 3 | Request body / Response body / cURL request |
| 6 | `payments/umap/mandates/generic/update.mdx` | 3 | Intent based / Collect based / Check mandate operation status |
| 7 | `payments/umap/mandates/one-shot/create.mdx` | 3 | Intent based / Collect based / Check mandate status |
| 8 | `payments/umap/mandates/recur/check-status.mdx` | 2 | Check status / Check status history |
| 9 | `payments/umap/mandates/reserve/create.mdx` | 3 | Intent based / Collect based / Check mandate status |
| 10 | `data/account-aggregator/api-integration/account-availability-apis.mdx` | 2 | SUCCESS / FAIL |

**Total: 10 files, 30 tabs**

## Notes

- Files 7, 9 have pre-existing parsing errors (`<a>` tag issues) unrelated to tabs
- File 8 has a pre-existing parsing error (`<a>` tag) unrelated to tabs
- These pre-existing errors won't affect or be affected by the tabs conversion

## Risks

- LOW: Same structural pattern as Batch 1
- All `####` headings confirmed as tab labels via file-by-file review
