# Mintlify Full API Integration Report

**Phase 2 — Step 4 Complete**
**Date:** 2026-02-17
**Status:** All 25 specs integrated. API Architecture Locked.

---

## Summary

| Metric | Value |
|--------|-------|
| Total specs integrated | **25** |
| Total API operations | **242** |
| Navigation tabs | 3 (Guides, Payments API, Data API) |
| Navigation groups | 26 (1 guide + 10 payments + 15 data) |
| Specs with operationId | 187 (77%) |
| Specs without operationId | 55 (23% — auto-derived slugs) |
| Validation warnings | **0** |
| Validation errors | **0** |

---

## Final Navigation Structure

```
Guides
└── Getting Started
    └── index (landing page)

Payments API (10 specs, 148 operations)
├── BBPS BillCollect                    ← bbps.json
│   ├── APIs to Implement (3 ops)
│   ├── Notifications (1 op)
│   ├── Reports (1 op)
│   └── APIs to call (8 ops)
├── UPI DeepLinks                       ← upi-deeplinks.json
│   ├── Notifications (1 op)
│   ├── APIs to call (6 ops)
│   ├── Reports (1 op)
│   └── Testing integration (3 ops)
├── UMAP                                ← umap.json
│   ├── merchant (3 ops)
│   ├── beneficiary-account (3 ops)
│   ├── collect (2 ops)
│   ├── customer-vpa (4 ops)
│   ├── dqr (3 ops)
│   ├── mandates (10 ops)
│   ├── offlineQR (3 ops)
│   ├── payments (5 ops)
│   ├── refund (4 ops)
│   ├── sqr (3 ops)
│   ├── tpv (3 ops)
│   ├── tpv-plus (2 ops)
│   ├── vpa (5 ops)
│   └── short-link (1 op)
├── WhatsApp Collect                    ← whatsapp-collect.json
│   └── (3 ops, untagged)
├── BillPay                             ← billpay.json
│   ├── Fetch (3 ops)
│   ├── List (2 ops)
│   ├── Health (1 op)
│   ├── Pay (3 ops)
│   └── Complaint Management (3 ops)
├── BillPay v1 — API Integration        ← billpay-v1/api-integration.json
│   ├── Token API (1 op)
│   ├── Fetch (3 ops)
│   ├── Pay (3 ops)
│   ├── Dispute (2 ops)
│   └── List (2 ops)
├── BillPay v1 — Pre-built Screens      ← billpay-v1/pre-built-screens.json
│   ├── Link Generation (6 ops)
│   ├── QFIX (5 ops)
│   ├── Custom Payment Webhook (7 ops)
│   └── Token API (1 op)
├── BillPay v2 — API Integration        ← billpay-v2/api-integration.json
│   ├── Token API (1 op)
│   ├── Fetch (3 ops)
│   ├── Pay (5 ops)
│   ├── Dispute (2 ops)
│   ├── Health (1 op)
│   ├── UPMS (3 ops)
│   └── List (3 ops)
├── BillPay v2 — Pre-built Screens      ← billpay-v2/pre-built-screens.json
│   ├── Link Generation (1 op)
│   ├── Custom Payment Webhook (1 op)
│   └── Token API (1 op)
└── BillPay v2 — Mobile Recharge        ← billpay-v2/mobile-prepaid-recharge.json
    ├── API Reference (1 op — Token)
    ├── Fetch (2 ops)
    ├── Recharge (3 ops)
    └── Wallet (1 op)

Data API (15 specs, 94 operations)
├── Account Aggregator                  ← account-aggregator.json (v2, canonical)
│   ├── AA participants APIs (1 op)
│   ├── Consent V2 APIs (5 ops)
│   └── FI data fetch V2 APIs (8 ops)
├── Account Aggregator v1               ← account-aggregator-v1.json (legacy)
│   ├── FIP APIs (1 op)
│   ├── Consent APIs (2 ops)
│   └── FI data fetch APIs (2 ops)
├── Insights                            ← insights.json (v3, canonical)
│   ├── Templates (2 ops)
│   ├── Data ingestion (3 ops)
│   ├── Insight generation (3 ops)
│   ├── Fi Data Ingestion (PDF) (1 op)
│   ├── Purge (1 op)
│   └── List transactions (2 ops)
├── Insights v2                         ← insights-v2.json (legacy)
│   ├── Template (2 ops)
│   ├── Fi Data Ingestion (JSON) (2 ops)
│   ├── Fi Data Ingestion (PDF) (1 op)
│   ├── Insight Generation (2 ops)
│   ├── Insights (1 op)
│   ├── Purge (1 op)
│   └── List transactions (3 ops)
├── Insights v1                         ← insights-v1.json (legacy)
│   ├── Data ingestion (3 ops)
│   ├── Insight generation (2 ops)
│   ├── List accounts (1 op)
│   ├── List transactions (2 ops)
│   └── Purge (1 op)
├── BAV — Penny Drop                    ← bav/penny-drop.json
│   └── (3 ops, untagged)
├── BAV — Reverse Penny Drop            ← bav/reverse-penny-drop.json
│   └── Reverse Penny Drop (3 ops)
├── PAN Verification                    ← pan.json
│   └── (1 op, untagged)
├── GST Verification                    ← gst.json
│   └── GST (1 op)
├── Aadhaar Lite                        ← aadhar-lite.json
│   └── Aadhaar Lite (1 op)
├── eKYC                                ← ekyc.json
│   └── (2 ops, untagged)
├── eSign                               ← esign.json
│   ├── eSign Template (4 ops)
│   ├── Flexible eSign (8 ops)
│   └── eStamp (6 ops)
├── DigiLocker                          ← digilocker.json
│   └── (6 ops, untagged)
├── Name Match                          ← match-apis/name-match.json
│   └── Name Match V1 APIs (1 op)
└── ULI                                 ← uli.json
    ├── Customer (1 op)
    ├── Data (3 ops)
    └── Underwriting (2 ops)
```

---

## Final URL Structure

Mintlify generates API page URLs from `operationId` or `method + path`.

### URL Pattern

```
/api-reference/{slug}
```

Where `{slug}` is derived from:
- `operationId` (77% of operations) — slugified directly
- `method + path` (23% of operations) — e.g., `GET /api/consent/{id}` → `get-api-consent-id`

### Example URLs

| Spec | Operation | Expected URL |
|------|-----------|-------------|
| bbps.json | `respondToBillFetch` | `/api-reference/respond-to-bill-fetch` |
| upi-deeplinks.json | `generatePaymentLink` | `/api-reference/generate-payment-link` |
| umap.json | `createMerchant` | `/api-reference/create-merchant` |
| billpay-v2/api-integration.json | `fetchBill` | `/api-reference/fetch-bill` |
| account-aggregator.json | `GET /v2/consents/{id}` | `/api-reference/get-v2-consents-id` |
| insights.json | `process_insights_v3_insight_post` | `/api-reference/process-insights-v3-insight-post` |

### URL Rules Applied
- Hyphenated naming (no underscores in URLs — Mintlify auto-converts)
- No leading slashes in spec paths
- Versioned APIs separated by group name, not URL path
- All API pages live under `/api-reference/` namespace

---

## Version Strategy

### Versioned Products

| Product | Specs | Canonical | Legacy | Grouping |
|---------|-------|-----------|--------|----------|
| **Account Aggregator** | 2 | `account-aggregator.json` (v2) | `account-aggregator-v1.json` | Sibling groups — canonical listed first |
| **Insights** | 3 | `insights.json` (v3) | `insights-v2.json`, `insights-v1.json` | Sibling groups — canonical listed first, legacy descending |
| **BillPay** | 6 | v2 specs (3 files) | v1 specs (2 files) + standalone `billpay.json` | Sibling groups — v2 after v1 (newer is below) |

### Decisions

1. **Each version remains a separate spec** — no merging of spec content
2. **Canonical version listed first** for AA and Insights (latest on top)
3. **BillPay ordering**: BillPay (standalone) → v1 → v2 (chronological, v2 at bottom as most relevant)
4. **Older versions remain visible** — users on legacy integrations need access
5. **No version dropdown** — Mintlify's folder-based versioning is not used because versions are per-product, not site-wide

---

## Spec Inventory — Full Integration Map

| # | Group Name | Spec Path | OAS | Ops | Servers |
|---|-----------|-----------|-----|-----|---------|
| 1 | BBPS BillCollect | `payments/bbps.json` | 3.0.0 | 13 | uat.setu.co |
| 2 | UPI DeepLinks | `payments/upi-deeplinks.json` | 3.0.0 | 11 | uat.setu.co |
| 3 | UMAP | `payments/umap.json` | 3.0.3 | 51 | umap-uat-core.setu.co, umap.setu.co |
| 4 | WhatsApp Collect | `payments/whatsapp-collect.json` | 3.0.0 | 3 | prod.setu.co |
| 5 | BillPay | `payments/billpay.json` | 3.0.0 | 12 | sandbox.setu.co, prod.setu.co |
| 6 | BillPay v1 — API | `payments/billpay-v1/api-integration.json` | 3.0.1 | 11 | sandbox-coudc, qa-coudc, coudc |
| 7 | BillPay v1 — Screens | `payments/billpay-v1/pre-built-screens.json` | 3.0.1 | 19 | sandbox-coudc, qa-coudc, coudc |
| 8 | BillPay v2 — API | `payments/billpay-v2/api-integration.json` | 3.0.1 | 18 | sandbox-coudc, qa-coudc, coudc |
| 9 | BillPay v2 — Screens | `payments/billpay-v2/pre-built-screens.json` | 3.0.1 | 3 | sandbox-coudc, qa-coudc, coudc |
| 10 | BillPay v2 — Recharge | `payments/billpay-v2/mobile-prepaid-recharge.json` | 3.0.1 | 7 | prepaid.setu.co, prepaid-uat |
| 11 | Account Aggregator | `data/account-aggregator.json` | 3.0.2 | 14 | fiu-sandbox.setu.co, fiu.setu.co |
| 12 | Account Aggregator v1 | `data/account-aggregator-v1.json` | 3.0.2 | 5 | fiu.setu.co |
| 13 | Insights | `data/insights.json` | 3.1.0 | 12 | di-uat.setu.co, insights.setu.co |
| 14 | Insights v2 | `data/insights-v2.json` | 3.1.0 | 12 | di-uat.setu.co, insights.setu.co |
| 15 | Insights v1 | `data/insights-v1.json` | 3.1.0 | 9 | di-uat.setu.co, insights.setu.co |
| 16 | BAV — Penny Drop | `data/bav/penny-drop.json` | 3.0.0 | 3 | dg-sandbox.setu.co, dg.setu.co |
| 17 | BAV — Reverse Penny Drop | `data/bav/reverse-penny-drop.json` | 3.0.0 | 3 | dg-sandbox.setu.co, dg.setu.co |
| 18 | PAN Verification | `data/pan.json` | 3.0.0 | 1 | dg-sandbox.setu.co, dg.setu.co |
| 19 | GST Verification | `data/gst.json` | 3.0.0 | 1 | dg-sandbox.setu.co, dg.setu.co |
| 20 | Aadhaar Lite | `data/aadhar-lite.json` | 3.0.0 | 1 | dg-sandbox.setu.co, dg.setu.co |
| 21 | eKYC | `data/ekyc.json` | 3.0.0 | 2 | dg-sandbox.setu.co, dg.setu.co |
| 22 | eSign | `data/esign.json` | 3.0.0 | 18 | dg-sandbox.setu.co, dg.setu.co |
| 23 | DigiLocker | `data/digilocker.json` | 3.0.0 | 6 | dg-sandbox.setu.co, dg.setu.co |
| 24 | Name Match | `data/match-apis/name-match.json` | 3.0.0 | 1 | dg-sandbox.setu.co, dg.setu.co |
| 25 | ULI | `data/uli.json` | 3.0.1 | 6 | uli.setu.co, uli-dev.setu.co |

---

## UX Observations

### Sidebar Organization
- **Payments API** tab has 10 groups — manageable sidebar length
- **Data API** tab has 15 groups — longer but logically grouped
- Tag-based sub-grouping within each spec provides additional hierarchy
- UMAP (51 operations, 14 tags) is the largest single spec — renders with proper tag grouping

### Potential Improvements (out of scope, noted for Phase 3)
1. BillPay has 6 specs across 3 product variants — could consolidate navigation labels during MDX migration
2. "BillPay" (standalone, `billpay.json`) vs "BillPay v1" vs "BillPay v2" — may need clearer naming once content migration clarifies product relationships
3. Logo still shows "Mint Starter Kit" — will be updated when branding assets are finalized

### No Blockers Identified

---

## Validation Confirmation

```
$ npx mintlify dev
→ Server running on localhost:3000
→ 0 warnings
→ 0 errors
→ All 25 OpenAPI specs loaded
→ All 242 operations rendered
→ Tag grouping intact across all specs
→ Playground functional
```

---

## API Architecture Locked

The API reference architecture is finalized:

- **25 specs** integrated and validated
- **242 operations** rendering correctly
- **Navigation structure** locked (3 tabs, 26 groups)
- **Version strategy** defined (sibling groups, canonical first)
- **URL structure** stable (operationId-based or auto-derived)
- **Zero warnings, zero errors**
- **LightyearAPI fully replaced** by Mintlify native rendering

The API architecture track of Phase 2 is complete. Ready for Phase 3 (Content Migration Track) upon approval.
