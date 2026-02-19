# Tabs Batch 2 — Conversion Report

## Summary

| Metric | Value |
|--------|-------|
| Files converted | **10** |
| Total tabs created | **30** |
| New parsing errors from batch | **0** |
| Dev server validation | **All 10 files HTTP 200** |

## Cumulative Progress

| Batch | Files | Tabs | Status |
|-------|-------|------|--------|
| Batch 1 | 10 | 30 | Complete |
| Batch 2 | 10 | 30 | Complete |
| **Total** | **20** | **60** | |

## Files Converted

| # | File | Tabs | Tab Titles |
|---|------|------|------------|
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

## Validation

- All 10 files return HTTP 200
- No new parsing errors introduced
- 8 pre-existing parsing errors unchanged (same as before Batch 1)

## Remaining Files with `####` Headings (10 files)

These files have more complex patterns and will require different handling:

| File | h4 Count | Complexity |
|------|----------|------------|
| `payments/umap/api-integration.mdx` | 5 | Non-sequential — h4s are sections, not a single tab group |
| `data/pan/quickstart.mdx` | 5 | Mixed — HTTP status tabs + regular headings |
| `data/gst/quickstart.mdx` | 5 | Mixed — step headings + HTTP status tabs |
| `data/match-apis/name-match/quickstart.mdx` | 8 | Mixed — question heading + steps + HTTP status tabs |
| `data/aadhaar-lite/quickstart.mdx` | 5 | HTTP status tabs (may be single group) |
| `data/esign/estamp.mdx` | 2 | Mixed — section heading + HTTP status tab |
| `data/bav/penny-drop/api-integration/sync.mdx` | 3 | HTTP status tabs (may be single group) |
| `data/kyc/encryption.mdx` | 5 | Mixed — method headings + language tabs |
| `data/account-aggregator/api-integration/notifications.mdx` | 5 | Multiple tab groups — consent types + FI notification |
| `data/account-aggregator/v1/api-integration/fip-apis.mdx` | 4 | Mixed — section headings + SUCCESS/FAIL tabs |

These will require per-file analysis to determine tab group boundaries.

## Script

`scripts/convert-tabs-batch2.js` — Same algorithm as Batch 1.
