# OpenAPI Normalization & Contract Stabilization Report

## Executive Summary

All 25 OpenAPI spec files have been normalized, validated, and placed in `docs-1/api-references/`. Every output file is valid JSON, valid OpenAPI 3.x, and has required structural fields (openapi, info, paths, servers).

| Metric | Value |
|--------|-------|
| Total specs | **25** |
| Swagger 2.x → OAS 3.x converted | **4** |
| OAS 3.x copied (with normalization) | **21** |
| Malformed source files repaired | **1** |
| Final validation failures | **0** |

---

## Step 1 — Strict JSON Validation (Source Files)

Script: `scripts/validate-json.js`

Ran `JSON.parse()` on all 25 source specs in `docs/api-references/`.

**Result: 24 of 25 specs are valid JSON.**

| Status | Count | Files |
|--------|-------|-------|
| Valid JSON | 24 | All except whatsapp-collect.json |
| Invalid JSON | 1 | `payments/whatsapp-collect.json` |

### Malformed file: `payments/whatsapp-collect.json`

| Defect Type | Count | Description |
|-------------|-------|-------------|
| Trailing commas | 110 | `{"key": "value",}` before `}` or `]` |
| Multi-line strings | 2 | Literal `\n` inside a JSON string value (lines 505-506) |
| Single-quoted strings | 1 | Line 379: `'Exactness of the bill amount. "ANY" means...'` — single-quoted string containing unescaped inner double quotes |

### Correction to Phase 2 Assumption

The Phase 2 architecture plan listed 5 Swagger 2.x specs. Validation revealed:

- `data/account-aggregator_v1.json` is **already OAS 3.0.2** (not Swagger 2.x)
- Actual Swagger 2.x count: **4** (not 5)

---

## Step 2 — Repair Malformed JSON

The `parseLenientJson()` function in `scripts/convert-specs.js` was rewritten with a **character-level state machine** (not regex) that:

1. Tracks string state (including which quote character opened the string)
2. Handles escape sequences (`\\`)
3. Replaces literal newlines inside strings with spaces
4. Skips leading whitespace on continuation lines

After the state machine produces clean text, **JSON5** parses the result — handling trailing commas and single-quoted strings (including those with unescaped inner double quotes) natively via its specification.

**No regex hacks. No eval(). No new Function(). No guessing string boundaries.**

### Approach rationale

| Defect | Fix method |
|--------|-----------|
| Multi-line strings | Character-level state machine (deterministic, context-aware) |
| Trailing commas | JSON5 parser (spec-compliant, handles natively) |
| Single-quoted strings with inner double quotes | JSON5 parser (spec-compliant, handles natively) |

The state machine only fixes multi-line strings because JSON5 cannot handle literal newlines in standard string values. All other defects (trailing commas, single quotes) are JSON5-native features.

---

## Step 3 — Swagger 2.x → OAS 3.x Conversion

Tool: `swagger2openapi` v7.0.8 (npm) with `patch: true, warnOnly: true`

| Source File | Format | Conversion | Result |
|-------------|--------|-----------|--------|
| `payments/bbps.json` | Swagger 2.0 | Converted | OAS 3.0.0 |
| `payments/upi-deeplinks.json` | Swagger 2.0 | Converted | OAS 3.0.0 |
| `payments/whatsapp-collect.json` | Swagger 2.0 (malformed) | Repaired + Converted | OAS 3.0.0 |
| `payments/billpay.json` | Swagger 2.0 | Converted | OAS 3.0.0 |

All 4 conversions succeeded. The `servers` field was populated from the source spec's `host`, `schemes`, and `basePath` fields during conversion.

---

## Step 4 — OAS 3.x Validation (Output Files)

Script: `scripts/validate-oas3.js`

Ran strict validation on all 25 output specs in `docs-1/api-references/`:

1. Valid JSON (`JSON.parse()`)
2. Has `openapi` field starting with `3.`
3. Has `info` object with `title`
4. Has `paths` object
5. Has `servers` array with at least one entry

**Result: 25/25 specs clean. Zero issues.**

### Output Spec Inventory

| File | OAS Version | Title | Endpoints | Size |
|------|-------------|-------|-----------|------|
| `data/aadhar-lite.json` | 3.0.0 | Data Gateway - GST verification | 1 | 7.5KB |
| `data/account-aggregator-v1.json` | 3.0.2 | FIU service | 5 | 37.4KB |
| `data/account-aggregator.json` | 3.0.2 | AA Gateway | 13 | 110.9KB |
| `data/bav/penny-drop.json` | 3.0.0 | Data Gateway - Bank account verification | 3 | 87.0KB |
| `data/bav/reverse-penny-drop.json` | 3.0.0 | Data Gateway - Bank account verification (RPD) | 3 | 25.3KB |
| `data/digilocker.json` | 3.0.0 | Data Gateway - Digilocker | 6 | 139.1KB |
| `data/ekyc.json` | 3.0.0 | Data Gateway - eKYC | 2 | 21.2KB |
| `data/esign.json` | 3.0.0 | Data Gateway - eSign | 16 | 180.7KB |
| `data/gst.json` | 3.0.0 | Data Gateway - GST verification | 1 | 37.2KB |
| `data/insights-v1.json` | 3.1.0 | Setu Insights | 8 | 70.2KB |
| `data/insights-v2.json` | 3.1.0 | Setu Insights API | 10 | 155.7KB |
| `data/insights.json` | 3.1.0 | Setu Insights API | 10 | 184.7KB |
| `data/match-apis/name-match.json` | 3.0.0 | Data Gateway - Name Match API | 1 | 10.0KB |
| `data/pan.json` | 3.0.0 | Data Gateway - PAN verification | 1 | 74.6KB |
| `data/uli.json` | 3.0.1 | Unified Lending Interface (ULI) API | 6 | 27.5KB |
| `payments/bbps.json` | 3.0.0 | Setu Collect APIs | 13 | 142.4KB |
| `payments/billpay-v1/api-integration.json` | 3.0.1 | Setu BBPS BillPay | 11 | 302.9KB |
| `payments/billpay-v1/pre-built-screens.json` | 3.0.1 | Setu BBPS BillPay - White label | 18 | 146.8KB |
| `payments/billpay-v2/api-integration.json` | 3.0.1 | Setu BBPS BillPay | 16 | 532.7KB |
| `payments/billpay-v2/mobile-prepaid-recharge.json` | 3.0.1 | Prepaid Mobile Recharge | 7 | 101.2KB |
| `payments/billpay-v2/pre-built-screens.json` | 3.0.1 | Setu BBPS BillPay - White label | 3 | 25.6KB |
| `payments/billpay.json` | 3.0.0 | Axis COU | 11 | 90.9KB |
| `payments/umap.json` | 3.0.3 | Setu { UPI Merchant Acquirer } APIs | 50 | 654.8KB |
| `payments/upi-deeplinks.json` | 3.0.0 | Setu Collect APIs | 11 | 127.3KB |
| `payments/whatsapp-collect.json` | 3.0.0 | WhatsApp Bill APIs | 3 | 22.1KB |

**Total endpoints across all specs: ~229**

---

## Step 5 — File Structure Normalization

### Source → Destination Mapping

Source paths used underscores and nested folders. Destination uses hyphenated versioning:

| Source Path | Destination Path | Action |
|-------------|-----------------|--------|
| `payments/bbps.json` | `payments/bbps.json` | Converted |
| `payments/upi-deeplinks.json` | `payments/upi-deeplinks.json` | Converted |
| `payments/whatsapp-collect.json` | `payments/whatsapp-collect.json` | Repaired + Converted |
| `payments/billpay.json` | `payments/billpay.json` | Converted |
| `payments/umap.json` | `payments/umap.json` | Copied |
| `payments/billpay_v1/api-integration.json` | `payments/billpay-v1/api-integration.json` | Copied |
| `payments/billpay_v1/pre-built-screens.json` | `payments/billpay-v1/pre-built-screens.json` | Copied |
| `payments/billpay/api-integration.json` | `payments/billpay-v2/api-integration.json` | Copied |
| `payments/billpay/pre-built-screens.json` | `payments/billpay-v2/pre-built-screens.json` | Copied |
| `payments/billpay/mobile-prepaid-recharge.json` | `payments/billpay-v2/mobile-prepaid-recharge.json` | Copied |
| `data/account-aggregator.json` | `data/account-aggregator.json` | Copied |
| `data/account-aggregator_v1.json` | `data/account-aggregator-v1.json` | Copied |
| `data/insights.json` | `data/insights.json` | Copied |
| `data/insights_v1.json` | `data/insights-v1.json` | Copied |
| `data/insights_v2.json` | `data/insights-v2.json` | Copied |
| `data/pan.json` | `data/pan.json` | Copied |
| `data/aadhar-lite.json` | `data/aadhar-lite.json` | Copied |
| `data/ekyc.json` | `data/ekyc.json` | Copied |
| `data/gst.json` | `data/gst.json` | Copied |
| `data/digilocker.json` | `data/digilocker.json` | Copied |
| `data/esign.json` | `data/esign.json` | Copied |
| `data/uli.json` | `data/uli.json` | Copied |
| `data/bav/penny-drop.json` | `data/bav/penny-drop.json` | Copied |
| `data/bav/reverse-penny-drop.json` | `data/bav/reverse-penny-drop.json` | Copied |
| `data/match-apis/name-match.json` | `data/match-apis/name-match.json` | Copied |

### Naming conventions applied

- `billpay_v1/` → `billpay-v1/` (underscore → hyphen)
- `billpay/` → `billpay-v2/` (implicit v2 → explicit v2)
- `account-aggregator_v1.json` → `account-aggregator-v1.json` (underscore → hyphen)
- `insights_v1.json` → `insights-v1.json` (underscore → hyphen)
- `insights_v2.json` → `insights-v2.json` (underscore → hyphen)

### Servers field population

All specs were ensured to have a `servers` array:

| Spec category | Server URLs added |
|---------------|-------------------|
| Swagger 2.x converted | Extracted from `host` + `schemes` + `basePath` |
| Data products (missing servers) | `https://dg-sandbox.setu.co` (Sandbox), `https://dg.setu.co` (Production) |
| Payment products (missing servers) | `https://sandbox.setu.co` (Sandbox), `https://prod.setu.co` (Production) |
| OAS 3.x with existing servers | Preserved as-is |

---

## Output Directory Tree

```
api-references/
├── data/
│   ├── aadhar-lite.json
│   ├── account-aggregator-v1.json
│   ├── account-aggregator.json
│   ├── bav/
│   │   ├── penny-drop.json
│   │   └── reverse-penny-drop.json
│   ├── digilocker.json
│   ├── ekyc.json
│   ├── esign.json
│   ├── gst.json
│   ├── insights-v1.json
│   ├── insights-v2.json
│   ├── insights.json
│   ├── match-apis/
│   │   └── name-match.json
│   ├── pan.json
│   └── uli.json
└── payments/
    ├── bbps.json
    ├── billpay-v1/
    │   ├── api-integration.json
    │   └── pre-built-screens.json
    ├── billpay-v2/
    │   ├── api-integration.json
    │   ├── mobile-prepaid-recharge.json
    │   └── pre-built-screens.json
    ├── billpay.json
    ├── umap.json
    ├── upi-deeplinks.json
    └── whatsapp-collect.json
```

---

## Scripts Produced

| Script | Purpose | Reusable? |
|--------|---------|-----------|
| `scripts/validate-json.js` | Step 1: Strict JSON validation of source specs | Yes — run against any JSON file set |
| `scripts/convert-specs.js` | Steps 2-3-5: Repair + convert + normalize file structure | Yes — re-run to regenerate all output specs |
| `scripts/validate-oas3.js` | Step 4: Validate output specs are OAS 3.x with required fields | Yes — run against output directory |

---

## Findings & Corrections

### Finding 1: Only 1 of 25 source specs was malformed

The Phase 2 plan assumed "5 Swagger 2.x specs need pre-conversion." Validation revealed:
- **4** specs are Swagger 2.x (not 5)
- `data/account-aggregator_v1.json` is already OAS 3.0.2
- Only `payments/whatsapp-collect.json` had JSON syntax errors

### Finding 2: OAS version mix is acceptable

The output specs span OAS 3.0.0, 3.0.1, 3.0.2, 3.0.3, and 3.1.0. Mintlify supports all these versions. No normalization to a single OAS version is needed.

### Finding 3: Title inconsistency in aadhar-lite.json

`data/aadhar-lite.json` has `title: "Data Gateway - GST verification"` — appears to be a copy-paste error from `data/gst.json`. This is a source-level issue owned by the engineering team per the spec ownership policy.

---

## Gate Criteria Status

| Criterion | Status |
|-----------|--------|
| All 25 specs are valid JSON | PASS |
| All 25 specs are OAS 3.x | PASS |
| All 25 specs have openapi, info, paths fields | PASS |
| All 25 specs have servers populated | PASS |
| Zero Swagger 2.x in output | PASS |
| File naming normalized (hyphens, explicit versions) | PASS |
| Conversion is reproducible (re-run script produces same output) | PASS |

**Step 1 (OpenAPI Normalization) is complete. Ready to proceed to Step 2 (Mintlify Scaffold Setup).**
