# Phase 2 — Mintlify Architecture Plan

## Setu Documentation: Information Architecture Design

**Date:** 2026-02-17
**Phase:** 2 — Architecture Design Only (No Code Modification)
**Status:** Complete

---

## Table of Contents

1. [Proposed Folder Structure](#1-proposed-folder-structure)
2. [Navigation Model (docs.json Design)](#2-navigation-model)
3. [Versioning Strategy Decision](#3-versioning-strategy-decision)
4. [OpenAPI Organization Strategy](#4-openapi-organization-strategy)
5. [URL Structure Design](#5-url-structure-design)
6. [LightyearAPI Replacement Plan](#6-lightyearapi-replacement-plan)
7. [Migration Execution Order](#7-migration-execution-order)
8. [OpenAPI Spec Ownership Policy](#8-openapi-spec-ownership-policy)
9. [Product Registry](#9-product-registry)
10. [Rendering Difference Acceptance Policy](#10-rendering-difference-acceptance-policy)
11. [Sidebar Scalability Plan](#11-sidebar-scalability-plan)

---

## 1. Proposed Folder Structure

### Decision: Mirror current `docs/content/` structure exactly

The folder structure in `docs-1` mirrors the current `docs/content/` path hierarchy. This preserves all existing URLs, avoids SEO breakage, and keeps the mental model identical for content authors.

### Versioning in folders

Versions are handled as **subfolders** within each product directory. The default (latest) version's content lives at the product root. Older versions live under `v1/`, `v2/` subfolders. This matches the current structure exactly.

**Reasoning:** Mintlify's global `versions` feature applies a site-wide version dropdown. Our versioning is per-product (BillPay has v1/v2, Insights has v1/v2/v3, Account Aggregator has v1/v2). A global dropdown would break — selecting "v3" would hide all non-v3 content site-wide. Folder-based versioning keeps each product's versions independent.

### Complete Folder Tree

```
docs-1/
├── docs.json
├── product-registry.yaml                    # Single source of truth for all products
├── favicon.svg
├── logo/
│   ├── light.svg
│   └── dark.svg
│
├── api-references/                          # All OpenAPI specs (pre-converted to OAS 3.x)
│   ├── payments/
│   │   ├── bbps.json                        # Converted from Swagger 2.x → OAS 3.x
│   │   ├── upi-deeplinks.json              # Converted from Swagger 2.x → OAS 3.x
│   │   ├── umap.json                        # Already OAS 3.0.3
│   │   ├── whatsapp-collect.json            # Converted from Swagger 2.x → OAS 3.x
│   │   ├── billpay.json                     # Converted from Swagger 2.x → OAS 3.x
│   │   ├── billpay-v1/
│   │   │   ├── api-integration.json         # Already OAS 3.0.1
│   │   │   └── pre-built-screens.json       # Already OAS 3.0.1
│   │   └── billpay-v2/
│   │       ├── api-integration.json         # Already OAS 3.0.1
│   │       ├── pre-built-screens.json       # Already OAS 3.0.1
│   │       └── mobile-prepaid-recharge.json # Already OAS 3.0.1
│   └── data/
│       ├── account-aggregator.json          # Already OAS 3.0.2 (v2)
│       ├── account-aggregator-v1.json       # Converted from Swagger 2.x → OAS 3.x
│       ├── insights.json                    # Already OAS 3.1.0 (v3)
│       ├── insights-v1.json                 # Already OAS 3.1.0
│       ├── insights-v2.json                 # Already OAS 3.1.0
│       ├── pan.json                         # Already OAS 3.0.0
│       ├── aadhar-lite.json                 # Already OAS 3.0.0
│       ├── ekyc.json                        # Already OAS 3.0.0
│       ├── gst.json                         # Already OAS 3.0.0
│       ├── digilocker.json                  # Already OAS 3.0.0
│       ├── esign.json                       # Already OAS 3.0.0
│       ├── uli.json                         # Already OAS 3.0.1
│       ├── bav/
│       │   ├── penny-drop.json              # Already OAS 3.0.0
│       │   └── reverse-penny-drop.json      # Already OAS 3.0.0
│       └── match-apis/
│           └── name-match.json              # Already OAS 3.0.0
│
├── payments/                                # PAYMENTS content
│   ├── bbps/                                # BBPS BillCollect
│   │   ├── overview.mdx
│   │   ├── quickstart/
│   │   │   ├── no-code-integration.mdx
│   │   │   └── api-integration/
│   │   │       ├── fetch-pay.mdx
│   │   │       └── validate-pay.mdx
│   │   ├── go-live.mdx
│   │   ├── notifications.mdx
│   │   ├── bill-structure/
│   │   │   └── special-cases.mdx
│   │   ├── reports.mdx
│   │   ├── resources/
│   │   │   ├── oauth.mdx
│   │   │   ├── jwt.mdx
│   │   │   ├── settlement-object.mdx
│   │   │   └── errors.mdx
│   │   └── axis.mdx                         # Hidden page (not in nav)
│   │
│   ├── billpay/                             # BBPS BillPay — default version (v2)
│   │   ├── overview.mdx
│   │   ├── api-integration/
│   │   │   ├── quickstart.mdx
│   │   │   ├── apis.mdx
│   │   │   ├── webhooks.mdx
│   │   │   ├── paying-bills/
│   │   │   │   ├── quickstart.mdx
│   │   │   │   ├── remittance_flows_guide.mdx
│   │   │   │   ├── customer-convenience-fee.mdx
│   │   │   │   ├── bill-payment-options.mdx
│   │   │   │   ├── multi-bill-processing.mdx
│   │   │   │   └── plan-mdm-integration.mdx
│   │   │   ├── v2-migration.mdx
│   │   │   ├── harmonization_of_tat.mdx
│   │   │   ├── upms.mdx
│   │   │   └── objects.mdx
│   │   ├── pre-built-screens/
│   │   │   ├── quickstart/
│   │   │   │   ├── website.mdx
│   │   │   │   ├── android.mdx
│   │   │   │   ├── iOS.mdx
│   │   │   │   └── cross-platform.mdx
│   │   │   ├── custom-payment/
│   │   │   │   ├── apis.mdx
│   │   │   │   ├── website.mdx
│   │   │   │   ├── android.mdx
│   │   │   │   ├── iOS.mdx
│   │   │   │   └── cross-platform.mdx
│   │   │   ├── webhooks.mdx
│   │   │   └── remitter-details.mdx
│   │   ├── mobile-prepaid-recharge/
│   │   │   ├── quickstart.mdx
│   │   │   ├── webhooks.mdx
│   │   │   └── ... (api-reference handled by OpenAPI)
│   │   └── v1/                              # BillPay v1 (deprecated version)
│   │       ├── overview.mdx
│   │       ├── api-integration/
│   │       │   ├── quickstart.mdx
│   │       │   ├── apis.mdx
│   │       │   ├── objects.mdx
│   │       │   ├── webhooks.mdx
│   │       │   └── deprecated/
│   │       │       ├── mock-environment.mdx
│   │       │       └── polling.mdx
│   │       └── pre-built-screens/
│   │           ├── quickstart/
│   │           │   ├── website.mdx
│   │           │   ├── android.mdx
│   │           │   ├── api.mdx
│   │           │   ├── iOS.mdx
│   │           │   └── cross-platform.mdx
│   │           ├── custom-payment/
│   │           │   ├── apis.mdx
│   │           │   ├── website.mdx
│   │           │   ├── android.mdx
│   │           │   ├── iOS.mdx
│   │           │   └── cross-platform.mdx
│   │           └── webhooks.mdx
│   │
│   ├── whatsapp-collect/                    # WhatsApp Collect
│   │   ├── overview.mdx
│   │   ├── journey.mdx
│   │   ├── reminders.mdx
│   │   ├── api-integration.mdx
│   │   └── errors.mdx
│   │
│   ├── upi-deeplinks/                       # UPI DeepLinks
│   │   ├── overview.mdx
│   │   ├── quickstart/
│   │   │   └── go-live.mdx
│   │   ├── sdks.mdx
│   │   ├── refunds.mdx
│   │   ├── reports.mdx
│   │   ├── notifications.mdx
│   │   ├── third-party-verification.mdx
│   │   └── resources/
│   │       ├── oauth.mdx
│   │       ├── jwt.mdx
│   │       └── settlement-object.mdx
│   │
│   └── umap/                                # UPI Setu (UMAP)
│       ├── overview.mdx
│       ├── quickstart/
│       │   ├── aggregators.mdx
│       │   └── merchants.mdx
│       ├── api-integration/
│       │   ├── aggregators.mdx
│       │   └── merchants.mdx
│       ├── merchant-onboarding/
│       │   ├── create-merchant-api.mdx
│       │   ├── check-vpa-availability-api.mdx
│       │   └── create-vpa-api.mdx
│       ├── payments/
│       │   ├── flash/
│       │   │   ├── create-dqr.mdx
│       │   │   ├── create-sqr.mdx
│       │   │   └── check-status.mdx
│       │   ├── collect/
│       │   │   ├── verify-customer-vpa-api.mdx
│       │   │   ├── create-collect-request.mdx
│       │   │   └── check-status.mdx
│       │   └── tpv/
│       │       ├── create-tpv.mdx
│       │       ├── check-status.mdx
│       │       └── life-cycle.mdx
│       ├── mandates/
│       │   ├── one-shot/
│       │   │   ├── create.mdx
│       │   │   ├── pre-debit-notify.mdx
│       │   │   ├── execute.mdx
│       │   │   └── check-status.mdx
│       │   ├── reserve/
│       │   │   ├── create.mdx
│       │   │   ├── execute.mdx
│       │   │   └── check-status.mdx
│       │   ├── recur/
│       │   │   ├── create.mdx
│       │   │   ├── pre-debit-notify.mdx
│       │   │   ├── execute.mdx
│       │   │   └── check-status.mdx
│       │   ├── reserve-plus/
│       │   │   ├── create.mdx
│       │   │   ├── execute.mdx
│       │   │   └── check-status.mdx
│       │   └── generic/
│       │       ├── update.mdx
│       │       ├── revoke.mdx
│       │       ├── pause.mdx
│       │       └── unpause.mdx
│       ├── refunds-disputes/
│       │   ├── create-refund-api.mdx
│       │   ├── check-refund-status-api.mdx
│       │   └── fetch-dispute-api.mdx
│       └── notifications/
│           ├── verify-signature.mdx
│           ├── payments.mdx
│           ├── mandates/
│           │   ├── create.mdx
│           │   ├── update.mdx
│           │   ├── revoke.mdx
│           │   ├── pause.mdx
│           │   ├── unpause.mdx
│           │   ├── notify.mdx
│           │   └── execute.mdx
│           ├── refunds.mdx
│           └── customer-vpa-verification.mdx
│
├── data/                                    # DATA content
│   ├── kyc/                                 # KYC (hub for identity products)
│   │   ├── overview.mdx
│   │   └── encryption.mdx
│   │
│   ├── pan/                                 # PAN Verification
│   │   └── quickstart.mdx
│   │
│   ├── esign/                               # Aadhaar eSign
│   │   ├── overview.mdx
│   │   ├── estamp.mdx
│   │   ├── quickstart.mdx
│   │   ├── flexi-esign.mdx
│   │   ├── pdf-templating.mdx
│   │   ├── name-match.mdx
│   │   ├── notifications.mdx
│   │   └── error-codes.mdx
│   │
│   ├── digilocker/                          # DigiLocker
│   │   ├── overview.mdx
│   │   ├── quickstart.mdx
│   │   ├── pulldrivinglicense.mdx
│   │   └── error-codes.mdx
│   │
│   ├── account-aggregator/                  # AA Gateway — default version (v2)
│   │   ├── overview.mdx
│   │   ├── quickstart.mdx
│   │   ├── multi-aa-gateway.mdx
│   │   ├── api-integration/
│   │   │   ├── consent-flow.mdx
│   │   │   ├── data-apis.mdx
│   │   │   ├── notifications.mdx
│   │   │   ├── fip-apis.mdx
│   │   │   └── account-availability-apis.mdx
│   │   ├── consent-object.mdx
│   │   ├── fi-data-types.mdx
│   │   ├── embed-setu-aa.mdx
│   │   ├── licenses-and-go-live/
│   │   │   ├── participants-in-aa.mdx
│   │   │   ├── licenses.mdx
│   │   │   └── go-live.mdx
│   │   └── v1/                              # AA v1 (deprecated)
│   │       ├── overview.mdx
│   │       ├── quickstart.mdx
│   │       ├── postman.mdx
│   │       ├── api-integration/
│   │       │   ├── consent-flow.mdx
│   │       │   ├── data-apis.mdx
│   │       │   ├── notifications.mdx
│   │       │   └── fip-apis.mdx
│   │       ├── consent-object.mdx
│   │       ├── fi-data-types.mdx
│   │       ├── migration-guide/
│   │       │   ├── consent-flow.mdx
│   │       │   ├── data-flow.mdx
│   │       │   └── notifications.mdx
│   │       ├── embed-setu-aa.mdx
│   │       └── licenses-and-go-live/
│   │           ├── participants-in-aa.mdx
│   │           ├── licenses.mdx
│   │           └── go-live.mdx
│   │
│   ├── bav/                                 # Bank Account Verification
│   │   ├── penny-drop/
│   │   │   ├── quickstart.mdx
│   │   │   ├── api-integration/
│   │   │   │   ├── sync.mdx
│   │   │   │   └── async.mdx
│   │   │   └── notifications.mdx
│   │   └── reverse-penny-drop/
│   │       ├── quickstart.mdx
│   │       ├── api-integration.mdx
│   │       └── webhook-authentication.mdx
│   │
│   ├── insights/                            # Insights — default version (v3)
│   │   ├── overview.mdx
│   │   ├── quickstart/
│   │   │   ├── api-integration.mdx
│   │   │   └── postman.mdx
│   │   ├── insights.mdx
│   │   ├── notifications.mdx
│   │   ├── error-code.mdx
│   │   ├── v2/                              # Insights v2
│   │   │   ├── overview.mdx
│   │   │   ├── quickstart.mdx
│   │   │   ├── insights.mdx
│   │   │   └── notifications.mdx
│   │   └── v1/                              # Insights v1
│   │       ├── overview.mdx
│   │       ├── quickstart/
│   │       │   ├── api-integration.mdx
│   │       │   └── postman.mdx
│   │       ├── insights.mdx
│   │       └── notifications.mdx
│   │
│   ├── uli/                                 # ULI
│   │   └── quickstart.mdx
│   │
│   ├── gst/                                 # GST Verification
│   │   └── quickstart.mdx
│   │
│   ├── match-apis/                          # Match APIs
│   │   └── name-match/
│   │       ├── overview.mdx
│   │       ├── quickstart.mdx
│   │       └── examples.mdx
│   │
│   └── ekyc/                                # eKYC
│       └── quickstart.mdx
│
└── dev-tools/                               # DEV TOOLS content
    └── bridge/                              # The Bridge — default version (v2)
        ├── overview.mdx
        ├── glossary.mdx
        ├── explore-and-configure-products.mdx
        ├── analytics-and-reports.mdx
        ├── settings.mdx
        ├── user-profile.mdx
        └── v1/                              # Bridge v1 (deprecated)
            ├── overview.mdx
            ├── reports/
            │   └── types.mdx
            └── org-settings/
                ├── people.mdx
                └── api-keys/
                    ├── jwt.mdx
                    └── oauth.mdx
```

### Key Decisions

| Decision | Choice | Reasoning |
|----------|--------|-----------|
| Versions as folders | **Yes** | Per-product versioning incompatible with Mintlify global versions |
| Default version at root | **Yes** | `/payments/billpay/overview` = v2 (default), preserves URLs |
| Old versions in subfolders | **Yes** | `/payments/billpay/v1/overview` = v1, preserves URLs |
| Mirror `docs/content/` paths | **Yes** | Zero URL breakage, zero SEO impact |
| API specs in `api-references/` | **Yes** | Separate from content, referenced via `openapi` field |
| Hidden pages still created | **Yes** | Pages exist at URLs but omitted from primary navigation |

---

## 2. Navigation Model

### docs.json Design

The navigation uses Mintlify's tab-based structure with three top-level tabs matching the current categories: **Payments**, **Data**, and **Dev Tools**.

Within each tab, products are organized as **groups**. Each product that has an OpenAPI spec gets an additional "API Reference" group where Mintlify auto-generates endpoint pages.

Pages with `visible_in_sidebar: false` in the current system are either:
- Omitted from navigation (still accessible via direct URL)
- Placed in a secondary/collapsed group

### Sample docs.json Draft

```json
{
  "$schema": "https://mintlify.com/docs.json",
  "theme": "mint",
  "name": "Setu Docs",
  "colors": {
    "primary": "#6C5CE7",
    "light": "#A29BFE",
    "dark": "#5B4FCF"
  },
  "favicon": "/favicon.svg",
  "logo": {
    "light": "/logo/light.svg",
    "dark": "/logo/dark.svg"
  },
  "openapi": [
    "api-references/payments/bbps.json",
    "api-references/payments/upi-deeplinks.json",
    "api-references/payments/umap.json",
    "api-references/payments/whatsapp-collect.json",
    "api-references/payments/billpay.json",
    "api-references/payments/billpay-v1/api-integration.json",
    "api-references/payments/billpay-v1/pre-built-screens.json",
    "api-references/payments/billpay-v2/api-integration.json",
    "api-references/payments/billpay-v2/pre-built-screens.json",
    "api-references/payments/billpay-v2/mobile-prepaid-recharge.json",
    "api-references/data/account-aggregator.json",
    "api-references/data/account-aggregator-v1.json",
    "api-references/data/insights.json",
    "api-references/data/insights-v1.json",
    "api-references/data/insights-v2.json",
    "api-references/data/pan.json",
    "api-references/data/aadhar-lite.json",
    "api-references/data/ekyc.json",
    "api-references/data/gst.json",
    "api-references/data/digilocker.json",
    "api-references/data/esign.json",
    "api-references/data/uli.json",
    "api-references/data/bav/penny-drop.json",
    "api-references/data/bav/reverse-penny-drop.json",
    "api-references/data/match-apis/name-match.json"
  ],
  "navigation": {
    "tabs": [
      {
        "tab": "Payments",
        "groups": [
          {
            "group": "BBPS BillCollect",
            "pages": [
              "payments/bbps/overview",
              {
                "group": "Quickstart",
                "pages": [
                  "payments/bbps/quickstart/no-code-integration",
                  {
                    "group": "API Integration",
                    "pages": [
                      "payments/bbps/quickstart/api-integration/fetch-pay",
                      "payments/bbps/quickstart/api-integration/validate-pay"
                    ]
                  }
                ]
              },
              "payments/bbps/go-live",
              "payments/bbps/notifications",
              {
                "group": "Bill Structure",
                "pages": [
                  "payments/bbps/bill-structure/special-cases"
                ]
              },
              "payments/bbps/reports",
              {
                "group": "Additional Resources",
                "pages": [
                  "payments/bbps/resources/oauth",
                  "payments/bbps/resources/jwt",
                  "payments/bbps/resources/settlement-object",
                  "payments/bbps/resources/errors"
                ]
              }
            ]
          },
          {
            "group": "BBPS BillCollect API Reference",
            "openapi": "api-references/payments/bbps.json",
            "pages": []
          },
          {
            "group": "BBPS BillPay",
            "pages": [
              "payments/billpay/overview",
              {
                "group": "API Integration",
                "pages": [
                  "payments/billpay/api-integration/quickstart",
                  "payments/billpay/api-integration/apis",
                  "payments/billpay/api-integration/webhooks",
                  {
                    "group": "Paying Bills",
                    "pages": [
                      "payments/billpay/api-integration/paying-bills/quickstart",
                      "payments/billpay/api-integration/paying-bills/remittance_flows_guide",
                      "payments/billpay/api-integration/paying-bills/customer-convenience-fee",
                      "payments/billpay/api-integration/paying-bills/bill-payment-options",
                      "payments/billpay/api-integration/paying-bills/multi-bill-processing",
                      "payments/billpay/api-integration/paying-bills/plan-mdm-integration"
                    ]
                  },
                  "payments/billpay/api-integration/v2-migration",
                  "payments/billpay/api-integration/harmonization_of_tat",
                  "payments/billpay/api-integration/upms",
                  "payments/billpay/api-integration/objects"
                ]
              },
              {
                "group": "Pre-built Screens",
                "pages": [
                  {
                    "group": "Quickstart",
                    "pages": [
                      "payments/billpay/pre-built-screens/quickstart/website",
                      "payments/billpay/pre-built-screens/quickstart/android",
                      "payments/billpay/pre-built-screens/quickstart/iOS",
                      "payments/billpay/pre-built-screens/quickstart/cross-platform"
                    ]
                  },
                  {
                    "group": "Custom Payment",
                    "pages": [
                      "payments/billpay/pre-built-screens/custom-payment/apis",
                      "payments/billpay/pre-built-screens/custom-payment/website",
                      "payments/billpay/pre-built-screens/custom-payment/android",
                      "payments/billpay/pre-built-screens/custom-payment/iOS",
                      "payments/billpay/pre-built-screens/custom-payment/cross-platform"
                    ]
                  },
                  "payments/billpay/pre-built-screens/webhooks",
                  "payments/billpay/pre-built-screens/remitter-details"
                ]
              },
              {
                "group": "Prepaid Recharge",
                "pages": [
                  "payments/billpay/mobile-prepaid-recharge/quickstart",
                  "payments/billpay/mobile-prepaid-recharge/webhooks"
                ]
              }
            ]
          },
          {
            "group": "BillPay API Integration API Reference",
            "openapi": "api-references/payments/billpay-v2/api-integration.json",
            "pages": []
          },
          {
            "group": "BillPay Pre-built Screens API Reference",
            "openapi": "api-references/payments/billpay-v2/pre-built-screens.json",
            "pages": []
          },
          {
            "group": "BillPay Prepaid Recharge API Reference",
            "openapi": "api-references/payments/billpay-v2/mobile-prepaid-recharge.json",
            "pages": []
          },
          {
            "group": "BillPay v1",
            "pages": [
              "payments/billpay/v1/overview",
              {
                "group": "API Integration (v1)",
                "pages": [
                  "payments/billpay/v1/api-integration/quickstart",
                  "payments/billpay/v1/api-integration/apis",
                  "payments/billpay/v1/api-integration/objects",
                  "payments/billpay/v1/api-integration/webhooks"
                ]
              },
              {
                "group": "Pre-built Screens (v1)",
                "pages": [
                  {
                    "group": "Quickstart",
                    "pages": [
                      "payments/billpay/v1/pre-built-screens/quickstart/website",
                      "payments/billpay/v1/pre-built-screens/quickstart/android",
                      "payments/billpay/v1/pre-built-screens/quickstart/iOS",
                      "payments/billpay/v1/pre-built-screens/quickstart/cross-platform"
                    ]
                  },
                  {
                    "group": "Custom Payment",
                    "pages": [
                      "payments/billpay/v1/pre-built-screens/custom-payment/apis",
                      "payments/billpay/v1/pre-built-screens/custom-payment/website",
                      "payments/billpay/v1/pre-built-screens/custom-payment/android",
                      "payments/billpay/v1/pre-built-screens/custom-payment/iOS",
                      "payments/billpay/v1/pre-built-screens/custom-payment/cross-platform"
                    ]
                  },
                  "payments/billpay/v1/pre-built-screens/webhooks"
                ]
              }
            ]
          },
          {
            "group": "BillPay v1 API Integration API Reference",
            "openapi": "api-references/payments/billpay-v1/api-integration.json",
            "pages": []
          },
          {
            "group": "BillPay v1 Pre-built Screens API Reference",
            "openapi": "api-references/payments/billpay-v1/pre-built-screens.json",
            "pages": []
          },
          {
            "group": "WhatsApp Collect",
            "pages": [
              "payments/whatsapp-collect/overview",
              "payments/whatsapp-collect/journey",
              "payments/whatsapp-collect/reminders",
              "payments/whatsapp-collect/api-integration",
              "payments/whatsapp-collect/errors"
            ]
          },
          {
            "group": "WhatsApp Collect API Reference",
            "openapi": "api-references/payments/whatsapp-collect.json",
            "pages": []
          },
          {
            "group": "UPI DeepLinks",
            "pages": [
              "payments/upi-deeplinks/overview",
              {
                "group": "Quickstart",
                "pages": [
                  "payments/upi-deeplinks/quickstart/go-live"
                ]
              },
              "payments/upi-deeplinks/sdks",
              "payments/upi-deeplinks/refunds",
              "payments/upi-deeplinks/reports",
              "payments/upi-deeplinks/notifications",
              "payments/upi-deeplinks/third-party-verification",
              {
                "group": "Additional Resources",
                "pages": [
                  "payments/upi-deeplinks/resources/oauth",
                  "payments/upi-deeplinks/resources/jwt",
                  "payments/upi-deeplinks/resources/settlement-object"
                ]
              }
            ]
          },
          {
            "group": "UPI DeepLinks API Reference",
            "openapi": "api-references/payments/upi-deeplinks.json",
            "pages": []
          },
          {
            "group": "UPI Setu",
            "pages": [
              "payments/umap/overview",
              {
                "group": "Quickstart",
                "pages": [
                  "payments/umap/quickstart/aggregators",
                  "payments/umap/quickstart/merchants"
                ]
              },
              {
                "group": "API Integration",
                "pages": [
                  "payments/umap/api-integration/aggregators",
                  "payments/umap/api-integration/merchants"
                ]
              },
              {
                "group": "Merchant Onboarding",
                "pages": [
                  "payments/umap/merchant-onboarding/create-merchant-api",
                  "payments/umap/merchant-onboarding/check-vpa-availability-api",
                  "payments/umap/merchant-onboarding/create-vpa-api"
                ]
              },
              {
                "group": "UPI Payments",
                "pages": [
                  {
                    "group": "Flash",
                    "pages": [
                      "payments/umap/payments/flash/create-dqr",
                      "payments/umap/payments/flash/create-sqr",
                      "payments/umap/payments/flash/check-status"
                    ]
                  },
                  {
                    "group": "Collect",
                    "pages": [
                      "payments/umap/payments/collect/verify-customer-vpa-api",
                      "payments/umap/payments/collect/create-collect-request",
                      "payments/umap/payments/collect/check-status"
                    ]
                  },
                  {
                    "group": "TPV",
                    "pages": [
                      "payments/umap/payments/tpv/create-tpv",
                      "payments/umap/payments/tpv/check-status",
                      "payments/umap/payments/tpv/life-cycle"
                    ]
                  }
                ]
              },
              {
                "group": "UPI Mandates",
                "pages": [
                  {
                    "group": "OneShot",
                    "pages": [
                      "payments/umap/mandates/one-shot/create",
                      "payments/umap/mandates/one-shot/pre-debit-notify",
                      "payments/umap/mandates/one-shot/execute",
                      "payments/umap/mandates/one-shot/check-status"
                    ]
                  },
                  {
                    "group": "Reserve",
                    "pages": [
                      "payments/umap/mandates/reserve/create",
                      "payments/umap/mandates/reserve/execute",
                      "payments/umap/mandates/reserve/check-status"
                    ]
                  },
                  {
                    "group": "Recur",
                    "pages": [
                      "payments/umap/mandates/recur/create",
                      "payments/umap/mandates/recur/pre-debit-notify",
                      "payments/umap/mandates/recur/execute",
                      "payments/umap/mandates/recur/check-status"
                    ]
                  },
                  {
                    "group": "ReservePlus",
                    "pages": [
                      "payments/umap/mandates/reserve-plus/create",
                      "payments/umap/mandates/reserve-plus/execute",
                      "payments/umap/mandates/reserve-plus/check-status"
                    ]
                  },
                  {
                    "group": "Mandate Operations",
                    "pages": [
                      "payments/umap/mandates/generic/update",
                      "payments/umap/mandates/generic/revoke",
                      "payments/umap/mandates/generic/pause",
                      "payments/umap/mandates/generic/unpause"
                    ]
                  }
                ]
              },
              {
                "group": "Refunds and Disputes",
                "pages": [
                  "payments/umap/refunds-disputes/create-refund-api",
                  "payments/umap/refunds-disputes/check-refund-status-api",
                  "payments/umap/refunds-disputes/fetch-dispute-api"
                ]
              },
              {
                "group": "Notifications",
                "pages": [
                  "payments/umap/notifications/verify-signature",
                  "payments/umap/notifications/payments",
                  {
                    "group": "Mandates",
                    "pages": [
                      "payments/umap/notifications/mandates/create",
                      "payments/umap/notifications/mandates/update",
                      "payments/umap/notifications/mandates/revoke",
                      "payments/umap/notifications/mandates/pause",
                      "payments/umap/notifications/mandates/unpause",
                      "payments/umap/notifications/mandates/notify",
                      "payments/umap/notifications/mandates/execute"
                    ]
                  },
                  "payments/umap/notifications/refunds",
                  "payments/umap/notifications/customer-vpa-verification"
                ]
              }
            ]
          },
          {
            "group": "UPI Setu API Reference",
            "openapi": "api-references/payments/umap.json",
            "pages": []
          }
        ]
      },
      {
        "tab": "Data",
        "groups": [
          {
            "group": "KYC",
            "pages": [
              "data/kyc/overview",
              "data/kyc/encryption"
            ]
          },
          {
            "group": "Aadhaar eSign",
            "pages": [
              "data/esign/overview",
              "data/esign/estamp",
              "data/esign/quickstart",
              "data/esign/flexi-esign",
              "data/esign/pdf-templating",
              "data/esign/name-match",
              "data/esign/notifications",
              "data/esign/error-codes"
            ]
          },
          {
            "group": "eSign API Reference",
            "openapi": "api-references/data/esign.json",
            "pages": []
          },
          {
            "group": "AA Gateway",
            "pages": [
              "data/account-aggregator/overview",
              "data/account-aggregator/quickstart",
              "data/account-aggregator/multi-aa-gateway",
              {
                "group": "API Integration",
                "pages": [
                  "data/account-aggregator/api-integration/consent-flow",
                  "data/account-aggregator/api-integration/data-apis",
                  "data/account-aggregator/api-integration/notifications",
                  "data/account-aggregator/api-integration/fip-apis",
                  "data/account-aggregator/api-integration/account-availability-apis"
                ]
              },
              "data/account-aggregator/consent-object",
              "data/account-aggregator/fi-data-types",
              "data/account-aggregator/embed-setu-aa",
              {
                "group": "Licenses and Go Live",
                "pages": [
                  "data/account-aggregator/licenses-and-go-live/participants-in-aa",
                  "data/account-aggregator/licenses-and-go-live/licenses",
                  "data/account-aggregator/licenses-and-go-live/go-live"
                ]
              }
            ]
          },
          {
            "group": "AA Gateway API Reference",
            "openapi": "api-references/data/account-aggregator.json",
            "pages": []
          },
          {
            "group": "AA Gateway v1",
            "pages": [
              "data/account-aggregator/v1/overview",
              "data/account-aggregator/v1/quickstart",
              "data/account-aggregator/v1/postman",
              {
                "group": "API Integration (v1)",
                "pages": [
                  "data/account-aggregator/v1/api-integration/consent-flow",
                  "data/account-aggregator/v1/api-integration/data-apis",
                  "data/account-aggregator/v1/api-integration/notifications",
                  "data/account-aggregator/v1/api-integration/fip-apis"
                ]
              },
              "data/account-aggregator/v1/consent-object",
              "data/account-aggregator/v1/fi-data-types",
              {
                "group": "Migration Guide",
                "pages": [
                  "data/account-aggregator/v1/migration-guide/consent-flow",
                  "data/account-aggregator/v1/migration-guide/data-flow",
                  "data/account-aggregator/v1/migration-guide/notifications"
                ]
              },
              "data/account-aggregator/v1/embed-setu-aa",
              {
                "group": "Licenses and Go Live (v1)",
                "pages": [
                  "data/account-aggregator/v1/licenses-and-go-live/participants-in-aa",
                  "data/account-aggregator/v1/licenses-and-go-live/licenses",
                  "data/account-aggregator/v1/licenses-and-go-live/go-live"
                ]
              }
            ]
          },
          {
            "group": "AA Gateway v1 API Reference",
            "openapi": "api-references/data/account-aggregator-v1.json",
            "pages": []
          },
          {
            "group": "Insights",
            "pages": [
              "data/insights/overview",
              {
                "group": "Quickstart",
                "pages": [
                  "data/insights/quickstart/postman",
                  "data/insights/quickstart/api-integration"
                ]
              },
              "data/insights/insights",
              "data/insights/notifications",
              "data/insights/error-code"
            ]
          },
          {
            "group": "Insights API Reference",
            "openapi": "api-references/data/insights.json",
            "pages": []
          },
          {
            "group": "Insights v2",
            "pages": [
              "data/insights/v2/overview",
              "data/insights/v2/quickstart",
              "data/insights/v2/insights",
              "data/insights/v2/notifications"
            ]
          },
          {
            "group": "Insights v2 API Reference",
            "openapi": "api-references/data/insights-v2.json",
            "pages": []
          },
          {
            "group": "Insights v1",
            "pages": [
              "data/insights/v1/overview",
              {
                "group": "Quickstart",
                "pages": [
                  "data/insights/v1/quickstart/postman",
                  "data/insights/v1/quickstart/api-integration"
                ]
              },
              "data/insights/v1/insights",
              "data/insights/v1/notifications"
            ]
          },
          {
            "group": "Insights v1 API Reference",
            "openapi": "api-references/data/insights-v1.json",
            "pages": []
          },
          {
            "group": "Bank Account Verification",
            "pages": [
              {
                "group": "Penny Drop",
                "pages": [
                  "data/bav/penny-drop/quickstart",
                  {
                    "group": "API Integration",
                    "pages": [
                      "data/bav/penny-drop/api-integration/sync",
                      "data/bav/penny-drop/api-integration/async"
                    ]
                  },
                  "data/bav/penny-drop/notifications"
                ]
              },
              {
                "group": "Reverse Penny Drop",
                "pages": [
                  "data/bav/reverse-penny-drop/quickstart",
                  "data/bav/reverse-penny-drop/api-integration",
                  "data/bav/reverse-penny-drop/webhook-authentication"
                ]
              }
            ]
          },
          {
            "group": "BAV Penny Drop API Reference",
            "openapi": "api-references/data/bav/penny-drop.json",
            "pages": []
          },
          {
            "group": "BAV Reverse Penny Drop API Reference",
            "openapi": "api-references/data/bav/reverse-penny-drop.json",
            "pages": []
          },
          {
            "group": "PAN Verification",
            "pages": [
              "data/pan/quickstart"
            ]
          },
          {
            "group": "PAN API Reference",
            "openapi": "api-references/data/pan.json",
            "pages": []
          },
          {
            "group": "DigiLocker",
            "pages": [
              "data/digilocker/overview",
              "data/digilocker/quickstart",
              "data/digilocker/pulldrivinglicense",
              "data/digilocker/error-codes"
            ]
          },
          {
            "group": "DigiLocker API Reference",
            "openapi": "api-references/data/digilocker.json",
            "pages": []
          },
          {
            "group": "eKYC",
            "pages": [
              "data/ekyc/quickstart"
            ]
          },
          {
            "group": "eKYC API Reference",
            "openapi": "api-references/data/ekyc.json",
            "pages": []
          },
          {
            "group": "GST Verification",
            "pages": [
              "data/gst/quickstart"
            ]
          },
          {
            "group": "GST API Reference",
            "openapi": "api-references/data/gst.json",
            "pages": []
          },
          {
            "group": "ULI",
            "pages": [
              "data/uli/quickstart"
            ]
          },
          {
            "group": "ULI API Reference",
            "openapi": "api-references/data/uli.json",
            "pages": []
          },
          {
            "group": "Match APIs",
            "pages": [
              {
                "group": "Name Match",
                "pages": [
                  "data/match-apis/name-match/overview",
                  "data/match-apis/name-match/quickstart",
                  "data/match-apis/name-match/examples"
                ]
              }
            ]
          },
          {
            "group": "Name Match API Reference",
            "openapi": "api-references/data/match-apis/name-match.json",
            "pages": []
          }
        ]
      },
      {
        "tab": "Dev Tools",
        "groups": [
          {
            "group": "The Bridge",
            "pages": [
              "dev-tools/bridge/overview",
              "dev-tools/bridge/glossary",
              "dev-tools/bridge/explore-and-configure-products",
              "dev-tools/bridge/analytics-and-reports",
              "dev-tools/bridge/settings",
              "dev-tools/bridge/user-profile"
            ]
          },
          {
            "group": "The Bridge v1",
            "pages": [
              "dev-tools/bridge/v1/overview",
              {
                "group": "Reports",
                "pages": [
                  "dev-tools/bridge/v1/reports/types"
                ]
              },
              {
                "group": "Org Settings",
                "pages": [
                  "dev-tools/bridge/v1/org-settings/people",
                  {
                    "group": "API Keys",
                    "pages": [
                      "dev-tools/bridge/v1/org-settings/api-keys/jwt",
                      "dev-tools/bridge/v1/org-settings/api-keys/oauth"
                    ]
                  }
                ]
              }
            ]
          }
        ]
      }
    ],
    "global": {
      "anchors": [
        {
          "anchor": "API Status",
          "href": "https://status.setu.co",
          "icon": "signal"
        },
        {
          "anchor": "Support",
          "href": "https://setu.co/contact-sales",
          "icon": "headset"
        }
      ]
    }
  },
  "navbar": {
    "links": [
      {
        "label": "Dashboard",
        "href": "https://bridge.setu.co"
      }
    ],
    "primary": {
      "type": "button",
      "label": "Get Started",
      "href": "https://bridge.setu.co/signup"
    }
  },
  "redirects": [
    { "source": "/payments/cou", "destination": "/payments/billpay/overview" },
    { "source": "/cou/api", "destination": "/payments/billpay/overview" },
    { "source": "/payments/umap", "destination": "/payments/umap/overview" },
    { "source": "/payments/bbps", "destination": "/payments/bbps/overview" },
    { "source": "/payments/bbps/quickstart/csv", "destination": "/payments/bbps/quickstart/no-code-integration" },
    { "source": "/payments/bbps/resources/reports", "destination": "/payments/bbps/reports" },
    { "source": "/payments/bbps/resources/generate-token", "destination": "/payments/bbps/resources/oauth" },
    { "source": "/payments/bbps/resources/split-settlement", "destination": "/payments/bbps/resources/settlement-object" },
    { "source": "/payments/bbps/quickstart/go-live", "destination": "/payments/bbps/go-live" },
    { "source": "/payments/billpay", "destination": "/payments/billpay/overview" },
    { "source": "/payments/billpay/quickstart/website", "destination": "/payments/billpay/pre-built-screens/quickstart" },
    { "source": "/payments/billpay/quickstart/android", "destination": "/payments/billpay/pre-built-screens/quickstart/android" },
    { "source": "/payments/billpay/quickstart/ios", "destination": "/payments/billpay/pre-built-screens/quickstart/ios" },
    { "source": "/payments/billpay/api-integration", "destination": "/payments/billpay/api-integration/quickstart" },
    { "source": "/payments/billpay/v1/api-integration", "destination": "/payments/billpay/v1/api-integration/quickstart" },
    { "source": "/payments/billpay/pre-built-screens", "destination": "/payments/billpay/pre-built-screens/quickstart" },
    { "source": "/payments/billpay/mobile-prepaid-recharge", "destination": "/payments/billpay/mobile-prepaid-recharge/quickstart" },
    { "source": "/payments/upi-deeplinks", "destination": "/payments/upi-deeplinks/overview" },
    { "source": "/payments/upi-deeplinks/resources/split-settlement", "destination": "/payments/upi-deeplinks/resources/settlement-object" },
    { "source": "/payments/upi-deeplinks/resources/generate-token", "destination": "/payments/upi-deeplinks/resources/oauth" },
    { "source": "/payments/umap/payments/intent-qr", "destination": "/payments/umap/payments/flash" },
    { "source": "/payments/umap/payments/collect-request", "destination": "/payments/umap/payments/collect" },
    { "source": "/payments/umap/mandates/otm", "destination": "/payments/umap/mandates/one-shot" },
    { "source": "/payments/umap/mandates/recurring", "destination": "/payments/umap/mandates/recur" },
    { "source": "/payments/umap/mandates/single-block-multi-debit", "destination": "/payments/umap/mandates/reserve-plus" },
    { "source": "/payments/whatsapp-collect", "destination": "/payments/whatsapp-collect/overview" },
    { "source": "/data/identity", "destination": "/data/kyc/overview" },
    { "source": "/data/identity/overview", "destination": "/data/kyc/overview" },
    { "source": "/data/kyc", "destination": "/data/kyc/overview" },
    { "source": "/data/insights", "destination": "/data/insights/overview" },
    { "source": "/data/bank-statement-analyser", "destination": "/data/insights/overview" },
    { "source": "/data/bank-statement-analyser/overview", "destination": "/data/insights/overview" },
    { "source": "/data/bank-statement-analyser/quickstart", "destination": "/data/insights/quickstart" },
    { "source": "/data/bav", "destination": "/data/bav/penny-drop/quickstart" },
    { "source": "/data/bav/quickstart", "destination": "/data/bav/penny-drop/quickstart" },
    { "source": "/data/bav/penny-drop", "destination": "/data/bav/penny-drop/quickstart" },
    { "source": "/data/bav/reverse-penny-drop", "destination": "/data/bav/reverse-penny-drop/quickstart" },
    { "source": "/data/pan", "destination": "/data/pan/quickstart" },
    { "source": "/data/esign", "destination": "/data/esign/overview" },
    { "source": "/data/digilocker", "destination": "/data/digilocker/overview" },
    { "source": "/data/gst", "destination": "/data/gst/quickstart" },
    { "source": "/data/ekyc", "destination": "/data/ekyc/quickstart" },
    { "source": "/data/match-apis", "destination": "/data/match-apis/name-match/overview" },
    { "source": "/data/match-apis/name-match", "destination": "/data/match-apis/name-match/overview" },
    { "source": "/data/uli", "destination": "/data/uli/quickstart" },
    { "source": "/data/account-aggregator", "destination": "/data/account-aggregator/overview" },
    { "source": "/dev-tools/bridge", "destination": "/dev-tools/bridge/overview" },
    { "source": "/dev-tools/bridge/v1", "destination": "/dev-tools/bridge/v1/overview" },
    { "source": "/collect/biller/bbps", "destination": "/payments/bbps/overview" },
    { "source": "/collect/biller/upi-deep-links", "destination": "/payments/upi-deeplinks/overview" },
    { "source": "/collect", "destination": "/payments/bbps/overview" },
    { "source": "/cou", "destination": "/payments/billpay/overview" },
    { "source": "/sample-category/sample-product", "destination": "/payments/bbps/overview" },
    { "source": "/docs-components", "destination": "/payments/bbps/overview" },
    { "source": "/setu-bot", "destination": "/payments/bbps/overview" }
  ],
  "feedback": {
    "thumbsRating": true
  },
  "contextual": {
    "options": ["copy", "view"]
  },
  "footer": {
    "socials": {
      "github": "https://github.com/SetuHQ",
      "linkedin": "https://linkedin.com/company/setuhq",
      "x": "https://x.com/setuhq"
    }
  }
}
```

### Navigation Design Principles

| Principle | Implementation |
|-----------|---------------|
| **Product-centric grouping** | Each product is a group within its category tab |
| **API reference adjacent to guides** | API reference groups immediately follow their product's guide group |
| **Version groups clearly labeled** | Older versions get "(v1)" suffix in group names |
| **Ordering preserved** | Page order within groups matches current `menuItems.json` ordering |
| **Hidden pages accessible** | Pages not in nav are still served at their URL |
| **No runtime JSON fetching** | Navigation is statically defined in `docs.json` |

---

## 3. Versioning Strategy Decision

### Decision: Option A — Folder-Based Versioning

### Why NOT Mintlify Global Versions (Option B)

Mintlify's `versions` feature creates a **site-wide version dropdown**. When a user selects "v1", ALL navigation groups without `"version": "v1"` are hidden.

Our versioning is **per-product**:

| Product | Versions | Default |
|---------|----------|---------|
| BBPS BillPay | v1, v2 | v2 |
| AA Gateway | v1, v2 | v2 |
| Insights | v1, v2, v3 | v3 |
| The Bridge | v1, v2 | v2 |

If we used global versions `["v1", "v2", "v3"]`:
- Selecting "v3" would hide all BillPay, AA, and Bridge content (they have no v3)
- Selecting "v1" would hide Insights v2 and v3 content
- Non-versioned products (BBPS BillCollect, UPI DeepLinks, etc.) would need to be tagged with ALL versions

This fundamentally breaks the user experience. **Rejected.**

### Why NOT Hybrid (Option C)

A hybrid approach would try to use Mintlify versions for some products while using folders for others. This creates inconsistency — some products use a dropdown, others use sidebar groups. Users would have two different mental models for version switching. **Rejected.**

### How Folder-Based Versioning Works

```
Per-product version strategy:

/payments/billpay/overview          → v2 content (default, latest)
/payments/billpay/v1/overview       → v1 content (deprecated)

/data/account-aggregator/overview   → v2 content (default, latest)
/data/account-aggregator/v1/overview → v1 content (deprecated)

/data/insights/overview             → v3 content (default, latest)
/data/insights/v2/overview          → v2 content
/data/insights/v1/overview          → v1 content (deprecated)

/dev-tools/bridge/overview          → v2 content (default, latest)
/dev-tools/bridge/v1/overview       → v1 content (deprecated)
```

### How Users Navigate Between Versions

In the current system, users switch versions via a custom dropdown. In Mintlify with folder-based versioning, users navigate between versions via:

1. **Sidebar navigation** — Version groups are clearly labeled (e.g., "BillPay" for v2, "BillPay v1" for v1) and visible in the sidebar
2. **Cross-links in content** — The default version's overview page can include a note linking to older versions
3. **Redirect from root** — `/payments/billpay/` redirects to `/payments/billpay/overview` (default version)

### Version Indicator in Content

Each deprecated version's overview page should include a callout:

```mdx
<Warning>
  You are viewing documentation for **v1** (deprecated).
  See the [latest version](/payments/billpay/overview).
</Warning>
```

### Per-Product Version Map

| Product | Default Path | Old Version Paths | Shared Content? |
|---------|-------------|-------------------|-----------------|
| **BillPay** | `/payments/billpay/` (v2) | `/payments/billpay/v1/` | No — v1 and v2 have different page structures |
| **AA Gateway** | `/data/account-aggregator/` (v2) | `/data/account-aggregator/v1/` | Partially — licenses/go-live pages overlap |
| **Insights** | `/data/insights/` (v3) | `/data/insights/v2/`, `/data/insights/v1/` | Partially — insights list pages overlap |
| **The Bridge** | `/dev-tools/bridge/` (v2) | `/dev-tools/bridge/v1/` | No — completely different page structures |

### Decision on Shared Content

Where v1 and v2 share identical pages (e.g., AA Gateway's "Licenses and Go Live"), content is **duplicated** across version folders rather than shared. Rationale:
- Eliminates cross-version coupling
- Allows each version to evolve independently
- Simpler mental model for content authors
- Minor content duplication is acceptable for ~10 shared pages

---

## 4. OpenAPI Organization Strategy

### Decision: Pre-convert all specs to OpenAPI 3.x, maintain current file structure

### Spec Inventory and Status

| Spec File | Current Format | Action Required |
|-----------|---------------|-----------------|
| `payments/bbps.json` | Swagger 2.0 | **Convert to OAS 3.x** |
| `payments/upi-deeplinks.json` | Swagger 2.0 | **Convert to OAS 3.x** |
| `payments/umap.json` | OAS 3.0.3 | None |
| `payments/whatsapp-collect.json` | Swagger 2.x (implicit) | **Convert to OAS 3.x** |
| `payments/billpay.json` | Swagger 2.x (implicit) | **Convert to OAS 3.x** |
| `payments/billpay-v1/api-integration.json` | OAS 3.0.1 | None |
| `payments/billpay-v1/pre-built-screens.json` | OAS 3.0.1 | None |
| `payments/billpay-v2/api-integration.json` | OAS 3.0.1 | None |
| `payments/billpay-v2/pre-built-screens.json` | OAS 3.0.1 | None |
| `payments/billpay-v2/mobile-prepaid-recharge.json` | OAS 3.0.1 | None |
| `data/account-aggregator.json` | OAS 3.0.2 | None |
| `data/account-aggregator-v1.json` | Swagger 2.x (implicit) | **Convert to OAS 3.x** |
| `data/insights.json` | OAS 3.1.0 | None |
| `data/insights-v1.json` | OAS 3.1.0 | None |
| `data/insights-v2.json` | OAS 3.1.0 | None |
| `data/pan.json` | OAS 3.0.0 | None |
| `data/aadhar-lite.json` | OAS 3.0.0 | None |
| `data/ekyc.json` | OAS 3.0.0 | None |
| `data/gst.json` | OAS 3.0.0 | None |
| `data/digilocker.json` | OAS 3.0.0 | None |
| `data/esign.json` | OAS 3.0.0 | None |
| `data/uli.json` | OAS 3.0.1 | None |
| `data/bav/penny-drop.json` | OAS 3.0.0 | None |
| `data/bav/reverse-penny-drop.json` | OAS 3.0.0 | None |
| `data/match-apis/name-match.json` | OAS 3.0.0 | None |

**Summary:** 5 specs need conversion, 20 are already OAS 3.x.

### Conversion Strategy

Use `swagger2openapi` (the same library currently used at runtime) to **pre-convert** the 5 Swagger 2.x specs as a one-time batch operation. The converted files replace the originals — no Swagger 2.x files ship in the Mintlify repo.

**Conversion validation:**
1. Convert each spec using `swagger2openapi`
2. Validate the output using `openapi-spec-validator` or `spectral`
3. Test each converted spec against Mintlify's rendering (visual inspection)
4. Verify `servers` field is present (required for Mintlify API playground)

### File Structure in docs-1

```
api-references/
├── payments/
│   ├── bbps.json                        # Converted
│   ├── upi-deeplinks.json              # Converted
│   ├── umap.json                        # As-is
│   ├── whatsapp-collect.json            # Converted
│   ├── billpay.json                     # Converted (general/legacy spec)
│   ├── billpay-v1/
│   │   ├── api-integration.json         # As-is
│   │   └── pre-built-screens.json       # As-is
│   └── billpay-v2/
│       ├── api-integration.json         # As-is
│       ├── pre-built-screens.json       # As-is
│       └── mobile-prepaid-recharge.json # As-is
└── data/
    ├── account-aggregator.json          # As-is (v2)
    ├── account-aggregator-v1.json       # Converted
    ├── insights.json                    # As-is (v3)
    ├── insights-v1.json                 # As-is
    ├── insights-v2.json                 # As-is
    ├── pan.json                         # As-is
    ├── aadhar-lite.json                 # As-is
    ├── ekyc.json                        # As-is
    ├── gst.json                         # As-is
    ├── digilocker.json                  # As-is
    ├── esign.json                       # As-is
    ├── uli.json                         # As-is
    ├── bav/
    │   ├── penny-drop.json              # As-is
    │   └── reverse-penny-drop.json      # As-is
    └── match-apis/
        └── name-match.json              # As-is
```

### Key Decisions

| Decision | Choice | Reasoning |
|----------|--------|-----------|
| **Pre-convert vs runtime convert** | Pre-convert | Eliminates runtime dependency on `swagger2openapi`; deterministic builds |
| **One combined spec vs separate** | Separate per product/sub-product | Matches current organization; allows per-product API reference groups |
| **JSON vs YAML** | JSON | Source files are already JSON; no benefit to converting |
| **Flatten vs versioned** | Versioned (matching content folders) | Spec versions align with content versions |
| **OAS 3.1.0 normalization** | No | Mintlify supports OAS 3.1.0; no need to downgrade |

### servers Field Requirement

Mintlify's API playground requires a `servers` field to send live requests. Each spec must have:

```json
{
  "servers": [
    {
      "url": "https://prod.setu.co",
      "description": "Production"
    },
    {
      "url": "https://sandbox.setu.co",
      "description": "Sandbox"
    }
  ]
}
```

During conversion, verify each spec has appropriate `servers` entries. If missing, add them based on the product's actual API base URLs.

---

## 5. URL Structure Design

### Decision: Preserve current URL structure exactly

### URL Format

```
/{category}/{product}/{page}
/{category}/{product}/{version}/{page}
```

**Examples:**

| Type | URL |
|------|-----|
| Product overview | `/payments/bbps/overview` |
| Nested guide page | `/payments/bbps/quickstart/api-integration/fetch-pay` |
| Versioned page (default) | `/payments/billpay/overview` (= v2) |
| Versioned page (old) | `/payments/billpay/v1/overview` |
| API reference (auto-generated) | `/payments/bbps/api-reference/{endpoint-slug}` |
| Data product | `/data/account-aggregator/api-integration/consent-flow` |
| Dev tools | `/dev-tools/bridge/overview` |

### URL Preservation Rules

1. **File path = URL path** — Mintlify derives URLs from file paths relative to the docs root. By mirroring the current `docs/content/` structure, all URLs are preserved automatically.

2. **No trailing slashes** — Mintlify serves pages without trailing slashes by default.

3. **Case sensitivity** — File names must match current URLs exactly (e.g., `iOS.mdx` for `/payments/billpay/pre-built-screens/quickstart/iOS`).

### Redirect Strategy

All 130+ redirects from `redirects.json` are converted to Mintlify's `redirects` array in `docs.json`. Format:

```json
{ "source": "/old-path", "destination": "/new-path" }
```

**Categories of redirects:**

| Category | Count | Example |
|----------|-------|---------|
| Product root → overview | ~20 | `/payments/bbps` → `/payments/bbps/overview` |
| Renamed paths | ~30 | `/payments/umap/payments/intent-qr` → `/payments/umap/payments/flash` |
| Legacy paths (pre-restructure) | ~50 | `/collect/biller/bbps` → `/payments/bbps/overview` |
| Removed products | ~10 | `/investments/deposits` → handled separately |
| Internal restructures | ~20 | `/payments/billpay/custom-payment` → `/payments/billpay/pre-built-screens/custom-payment` |

### SEO Considerations

- All existing URLs are preserved (file paths match)
- All redirects are 301 permanent redirects (Mintlify default)
- Canonical URLs are automatically set by Mintlify
- `<title>` tags will use frontmatter `title` field (preserving current `page_title` values)
- OpenAPI-generated pages get new URLs (e.g., `/payments/bbps/api-reference/get-bill`) — these are new pages, not URL changes

### API Reference URL Changes

The current system has single API reference pages per product (e.g., `/payments/bbps/api-reference`). Mintlify auto-generates individual endpoint pages. This means:

| Current | Mintlify |
|---------|----------|
| `/payments/bbps/api-reference` (single page) | `/payments/bbps/api-reference/get-bills` (per endpoint) |
| `/payments/upi-deeplinks/api-reference` (single page) | `/payments/upi-deeplinks/api-reference/create-payment-link` (per endpoint) |

The old single-page API reference URL should redirect to the first endpoint page or an API reference index page. Add redirects for these.

---

## 6. LightyearAPI Replacement Plan

### Current State

LightyearAPI is a custom-built API documentation engine comprising 30+ files in `docs-mdx/components/LightyearAPI/`. It provides:

1. **OpenAPI parsing** — Custom parser for OAS v3 schemas with allOf/oneOf/anyOf resolution
2. **Schema rendering** — Nested object tree display with type annotations
3. **Code snippet generation** — Multi-language request examples via `openapi-snippet`
4. **Language switcher** — Toggle between cURL, Python, JavaScript, etc.
5. **Try-it feature** — Interactive API console (sends real requests)
6. **Navigation** — Auto-generated sidebar from spec paths

### How Mintlify Replaces Each Feature

| LightyearAPI Feature | Mintlify Equivalent | Notes |
|---------------------|-------------------|-------|
| OpenAPI parsing | **Built-in** — Mintlify parses OAS 3.x natively | Supports allOf/oneOf/anyOf |
| Schema rendering | **Built-in** — Interactive schema explorer | Collapsible nested objects, type display |
| Code snippet generation | **Built-in** — Auto-generated code examples | Supports cURL, Python, JavaScript, Go, Ruby, Java, PHP |
| Language switcher | **Built-in** — Language tabs on each endpoint | |
| Try-it feature | **Built-in** — API Playground | Requires `servers` field in spec; supports auth headers |
| Sidebar navigation | **Built-in** — Auto-generated from spec paths/tags | Uses `operationId` or path for page slugs |
| Swagger 2.x conversion | **Not supported** — Mintlify requires OAS 3.x | Pre-convert before migration (see Section 4) |

### Removal Steps

1. **Do not copy** any LightyearAPI code to docs-1
2. **Do not copy** any API route (`/api/api-navs.js`, `/api/get-json-data.js`)
3. **Do not copy** any parser code (`parser/open-api/v3/`)
4. **Pre-convert** all Swagger 2.x specs to OAS 3.x
5. **Add `servers` field** to all specs (required for playground)
6. **Reference specs** in `docs.json` via `openapi` field on navigation groups
7. **Validate** each spec renders correctly in Mintlify

### Risks if OpenAPI Specs Are Malformed

| Risk | Impact | Mitigation |
|------|--------|------------|
| Missing `servers` field | API playground won't send requests | Add `servers` during spec preparation |
| Invalid `$ref` references | Spec fails to parse entirely | Validate with `spectral` before migration |
| External `$ref` (cross-file) | Mintlify only supports internal `$ref` | Inline external references during preparation |
| Inconsistent `operationId` | Auto-generated page slugs may be ugly | Review and standardize `operationId` values |
| Missing `description` on endpoints | Pages render with empty descriptions | Add descriptions during spec review |
| allOf/oneOf/anyOf edge cases | Schema display may differ from LightyearAPI's custom rendering | Manual comparison; accept Mintlify's rendering |
| OAS 3.1.0 features | Some 3.1.0-specific features may not render | Mintlify supports 3.1.0; test individually |
| Large spec files | May hit parsing limits | Mintlify handles large specs; test with largest (UMAP) |

### Validation Plan

For each of the 25 OpenAPI specs:
1. Run `spectral lint` to catch spec errors
2. Deploy to Mintlify preview and verify:
   - All endpoints appear in navigation
   - Request/response schemas render correctly
   - Code snippets are generated
   - API playground can send requests (if `servers` is set)
3. Compare key endpoint rendering against current LightyearAPI rendering
4. Document any rendering differences (accept if minor)

---

## 7. Migration Execution Order

### Phase 3 Execution Sequence

```
Step 1: OpenAPI Normalization
├── Convert 5 Swagger 2.x specs to OAS 3.x
├── Add/verify `servers` field on all 25 specs
├── Validate all specs with spectral/lint
├── Standardize operationId values
└── Resolve any external $ref references

Step 2: Mintlify Scaffold
├── Replace starter kit docs.json with production config
├── Set up logo, colors, favicon
├── Configure redirects array
├── Set up feedback, footer, navbar
└── Verify Mintlify dev server runs

Step 3: Early OpenAPI Rendering Validation (NEW — de-risk before MDX migration)
├── Integrate 2–3 representative products as pilot:
│   ├── BBPS BillCollect (Swagger 2.x → converted, payments category)
│   ├── BillPay v2 (multiple sub-specs, versioned product)
│   └── Insights v3 (OAS 3.1.0, data category, 3 version tiers)
├── Wire pilot specs to navigation groups via openapi field
├── Validate for each pilot product:
│   ├── All endpoints appear in navigation
│   ├── Schema rendering (allOf/oneOf/anyOf resolution)
│   ├── Code snippet generation (cURL, Python, JS)
│   ├── API playground sends requests (servers field)
│   └── Acceptable rendering vs current LightyearAPI
├── Document rendering differences — accept "different but correct"
├── Fix any spec issues surfaced before proceeding
└── GATE: Pilot products render acceptably → proceed to full integration

Step 4: Full OpenAPI Integration
├── Copy remaining 22 specs (converted) to api-references/
├── Wire all specs to navigation groups
├── Verify API playground renders for every product
└── Fix any remaining spec issues

Step 5: Content Folder Creation
├── Create full folder tree (payments/, data/, dev-tools/)
├── Verify folder structure matches URL requirements
└── No content files yet — just empty directories

Step 6: Automated MDX Transform
├── Build transformation scripts for automatable components:
│   ├── CodeBlockWithCopy → fenced code blocks (987 instances)
│   ├── WasPageHelpful → delete (194 instances)
│   ├── NextPage → delete (69 instances)
│   ├── Callout → Note/Warning/Tip/Info (345 instances)
│   ├── Badge → bold/inline code (179 instances)
│   ├── Text → unwrap (386 instances)
│   ├── Element → unwrap to HTML (41 instances)
│   ├── MainImage → Frame/img (40 instances)
│   ├── Heading → # headings (32 instances)
│   └── NestedEndpoints → delete (8 instances)
├── Run transforms on all 299 MDX files
├── Copy transformed files to docs-1 content folders
└── Verify Mintlify builds without errors

Step 7: Semi-Manual Component Migration
├── Tabs restructuring (113 instances across 58 files)
│   ├── Simple tabs (string content) — regex transform
│   └── Complex tabs (nested JSX) — manual restructure
├── Row + Portion → Columns/CardGroup (163 instances)
├── Card prop mapping (218 instances)
└── Single-use components (SDKs, KYC, UMAPPayments, UMAPMandates, ReadMore)

Step 8: Manual Edge-Case Review
├── Verify all 299 pages render correctly
├── Fix any MDX compilation errors
├── Review complex pages with multiple nested components
├── Check image references (Google Cloud Storage URLs)
└── Verify internal cross-links between pages

Step 9: Automated Redirect Verification (NEW)
├── Run redirect validation script:
│   ├── All 130+ source paths resolve to valid destination pages
│   ├── No redirect loops detected
│   ├── No broken legacy links
│   └── All destination pages exist in docs-1
├── Verify API reference redirects (single-page → per-endpoint)
└── Generate redirect coverage report

Step 10: Pre-Deployment Validation
├── Full Mintlify build (zero errors)
├── Visual comparison: sample pages vs current site
├── API playground testing: one endpoint per product
├── Mobile responsiveness check
├── SEO: verify page titles, meta descriptions, canonical URLs
├── Redirect testing: end-to-end verification
└── Search functionality verification

Step 11: Deployment
├── Deploy to Mintlify preview environment
├── Stakeholder review
├── DNS cutover planning
├── Production deployment
└── Post-deployment monitoring
```

### Dependency Graph

```
Step 1 (OpenAPI Normalize) ──→ Step 3 (Pilot Validation) ──→ Step 4 (Full OpenAPI) ──→ Step 10 (Validation)
                                                                                              ↓
Step 2 (Scaffold) ──→ Step 5 (Folders) ──→ Step 6 (Auto Transform) ──→ Step 7 (Semi-Manual) ──→ Step 8 (Review) ──→ Step 9 (Redirects) ──→ Step 10 ──→ Step 11
```

Steps 1 and 2 can run in parallel.
Step 3 is a **mandatory gate** — must pass before investing in full MDX migration.
Steps 4 and 5 can run in parallel (after their dependencies).
Steps 6, 7, 8 must be sequential.
Step 9 can run after Step 8 (or in parallel with late Step 8 work).
Step 10 requires all prior steps.

### Estimated Scope per Step

| Step | Files Affected | Automation Level |
|------|---------------|-----------------|
| 1. OpenAPI Normalization | 5 specs | Tool-assisted |
| 2. Mintlify Scaffold | 1 file (docs.json) + assets | Manual |
| 3. Early OpenAPI Validation | 3 pilot products (~8 specs) | Manual |
| 4. Full OpenAPI Integration | Remaining 17 specs | Manual config |
| 5. Content Folders | ~50 directories | Script |
| 6. Automated MDX Transform | 299 files, ~2,281 instances | **Fully automated** |
| 7. Semi-Manual Migration | ~80 files, ~514 instances | Semi-automated |
| 8. Manual Review | 299 files | Manual |
| 9. Redirect Verification | 130+ redirects | **Automated script** |
| 10. Validation | All files | Manual + automated |
| 11. Deployment | Infrastructure | Manual |

---

## Evaluation Gate Checklist

Before Phase 3 begins, the following must be confirmed:

| Criterion | Status |
|-----------|--------|
| Folder structure approved | Pending approval |
| Versioning model locked (folder-based) | Pending approval |
| docs.json draft approved | Pending approval |
| OpenAPI organization locked | Pending approval |
| URL structure confirmed (preserve current) | Pending approval |
| LightyearAPI removal approach confirmed | Pending approval |
| Migration execution sequence approved | Pending approval |
| Redirect list complete | Pending approval |
| OpenAPI spec ownership clarified | Pending approval |
| Product registry created | Pending approval |
| Rendering difference acceptance acknowledged | Pending approval |

**Only proceed to Phase 3 after all criteria are approved.**

---

## 8. OpenAPI Spec Ownership Policy

### Problem

With OpenAPI specs now directly consumed by Mintlify (no custom rendering layer), there is a risk of spec drift between backend API contracts and documentation. If the docs team modifies schema structure to "fix rendering," the spec diverges from the actual API behavior.

### Policy

| Rule | Description |
|------|-------------|
| **Engineering owns OpenAPI schemas** | The API team that builds the service is the authoritative owner of its OpenAPI spec |
| **Docs team must not modify schema structure** | Do not add/remove/rename fields, change types, alter required flags, or modify allOf/oneOf/anyOf composition to fix rendering issues |
| **Docs team may modify** | `info.title`, `info.description`, endpoint `summary`/`description` fields, `x-` extension fields, tag descriptions, example values |
| **Schema changes require API contract owner approval** | Any structural spec change must go through the owning engineering team via PR review |
| **Spec updates flow from backend to docs** | When an API changes, engineering updates the spec and docs pulls the new version |

### Allowed Docs-Team Edits

These fields are safe to edit without engineering review:

```yaml
# Safe to edit
info.title
info.description
info.contact
paths.*.summary
paths.*.description
paths.*.parameters.*.description
components.schemas.*.description
tags.*.description
x-mintlify-*  # Mintlify-specific extensions
externalDocs

# NOT safe to edit (requires engineering review)
paths.*.parameters.*.schema
paths.*.requestBody.content.*.schema
paths.*.responses.*.content.*.schema
components.schemas.*.properties
components.schemas.*.required
components.schemas.*.allOf / oneOf / anyOf
servers
security
```

### Enforcement

- OpenAPI specs in `api-references/` should be treated as **imported artifacts**, not authored docs content
- If Mintlify renders a schema differently than expected, the response is to verify the spec is correct (not to modify it for rendering)
- A `CODEOWNERS` file should protect `api-references/` requiring engineering review for structural changes

---

## 9. Product Registry

### Purpose

A single structured file that serves as the **source of truth** for all documentation products. Prevents default version confusion, spec misalignment, version navigation inconsistencies, and governance drift.

### File: `product-registry.yaml`

Located at the root of the docs-1 repo. See the separate `product-registry.yaml` file for the full registry.

### What It Tracks

| Field | Purpose |
|-------|---------|
| `name` | Display name in navigation |
| `path` | URL path segment |
| `category` | Top-level tab (payments, data, dev-tools) |
| `status` | active, deprecated, beta, internal |
| `default_version` | Which version is shown at the product root path |
| `versions` | All available versions with their status |
| `openapi_specs` | Location of each spec file (with format noted) |
| `owner` | Engineering team responsible for the product |
| `base_urls` | Production and sandbox API base URLs |

### Usage

- **During migration:** Verify every product's version, spec, and status before converting
- **Post-migration:** Reference when adding new products, versions, or specs
- **Governance:** Review periodically to catch stale products, missing specs, or version misalignment

---

## 10. Rendering Difference Acceptance Policy

### Principle

Mintlify will not render API schemas identically to LightyearAPI. **This is expected and acceptable.** The goal is simplification, not replication.

### Policy

| Guideline | Detail |
|-----------|--------|
| **Do not attempt to recreate LightyearAPI rendering** | LightyearAPI's custom schema display, code snippets, and layout were built for Next.js. Mintlify has its own rendering engine. |
| **Accept "different but correct"** | If the OpenAPI spec is valid and Mintlify renders it accurately according to the spec, the rendering is acceptable — even if it looks different from LightyearAPI |
| **Do not build custom layers on top of Mintlify** | No custom React components, no MDX wrappers for API pages, no CSS overrides to match LightyearAPI's look |
| **Report only when incorrect** | Flag rendering issues only when Mintlify renders something **wrong** (missing fields, incorrect types, broken schemas) — not merely different |

### Expected Differences

| Area | LightyearAPI | Mintlify | Accept? |
|------|-------------|----------|---------|
| Schema tree layout | Custom nested tree with expand/collapse | Mintlify's interactive schema explorer | **Yes** |
| Code snippets | `openapi-snippet` library, custom language list | Mintlify built-in generator | **Yes** |
| Request body rendering | Custom form-style display | Mintlify's property table | **Yes** |
| Response display | Custom tabbed viewer | Mintlify's response section | **Yes** |
| Try-it console | Custom implementation | Mintlify API Playground | **Yes** |
| Color scheme / typography | `styled-components` theme | Mintlify theme (configurable in docs.json) | **Yes** |

### When to Escalate

Escalate only if:
1. An endpoint is completely missing from navigation
2. A required field is not displayed in the schema
3. The API playground sends malformed requests
4. allOf/oneOf/anyOf resolution produces incorrect schemas

---

## 11. Sidebar Scalability Plan

### Problem

As products add more versions (v3, v4, etc.), folder-based versioning will add more groups to the sidebar, creating clutter.

### Current State

4 products have versions, totaling 10 version groups in the sidebar:
- BillPay: 2 groups (v2 default + v1)
- AA Gateway: 2 groups (v2 default + v1)
- Insights: 3 groups (v3 default + v2 + v1)
- The Bridge: 2 groups (v2 default + v1)

This is manageable today.

### Trigger for Action

If any product exceeds 3 visible version groups in the sidebar, or the total version groups exceed 15, apply the scalability strategy.

### Long-Term Strategy: Collapsed "Older Versions" Group

When version clutter becomes an issue, restructure navigation:

```json
{
  "group": "Insights",
  "pages": ["data/insights/overview", "..."]
},
{
  "group": "Insights API Reference",
  "openapi": "api-references/data/insights.json",
  "pages": []
},
{
  "group": "Insights — Older Versions",
  "expanded": false,
  "pages": [
    {
      "group": "v2",
      "pages": ["data/insights/v2/overview", "..."]
    },
    {
      "group": "v1",
      "pages": ["data/insights/v1/overview", "..."]
    }
  ]
}
```

The `"expanded": false` property keeps the group collapsed by default, hiding older versions until the user explicitly expands them.

### Not Needed Now

This is a **future consideration** — the current 10 version groups are well within acceptable limits. Document it now so the pattern is established when needed.

---

## Appendix A: Products Not in Primary Navigation

These products have `visible_in_sidebar: false` in the current system. Their content pages exist but are not listed in primary navigation.

| Product | Path | Reason Hidden | Recommendation |
|---------|------|--------------|----------------|
| PAN Verification | `/data/pan/` | Likely under KYC umbrella | Include in Data tab nav |
| DigiLocker | `/data/digilocker/` | Likely under KYC umbrella | Include in Data tab nav |
| BAV | `/data/bav/` | Likely under KYC umbrella | Include in Data tab nav |
| ULI | `/data/uli/` | May be beta/unreleased | Include in Data tab nav |
| GST Verification | `/data/gst/` | Likely under KYC umbrella | Include in Data tab nav |
| Match APIs | `/data/match-apis/` | Likely under KYC umbrella | Include in Data tab nav |
| eKYC | `/data/ekyc/` | Likely under KYC umbrella | Include in Data tab nav |
| BBPS Axis | `/payments/bbps/axis` | Internal/partner-specific | Omit from nav |
| Sample Category | `/sample-category/` | Test content | Omit entirely |
| BillPay MCP Server | `/payments/billpay/mcp/` | Not yet launched | Omit from nav |

**Decision:** Include all hidden data products in the Data tab navigation. They are legitimate products with API references and should be discoverable. The KYC overview page can serve as a hub linking to them. The docs.json draft above already includes these products.

## Appendix B: Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| MDX file names | Lowercase, hyphenated | `api-integration.mdx` |
| Folder names | Lowercase, hyphenated | `account-aggregator/` |
| Version folders | `v1/`, `v2/`, `v3/` | `insights/v1/` |
| OpenAPI spec files | Lowercase, hyphenated, `.json` | `account-aggregator-v1.json` |
| Navigation group names | Title case, product name | "AA Gateway" |
| Tab names | Title case, category | "Payments" |
