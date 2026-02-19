# Mintlify OpenAPI Strict Compliance Fix Report

**Phase 2 — Step 2A Complete**
**Date:** 2026-02-17
**Status:** All 25 specs pass Mintlify validation with zero warnings and zero errors.

---

## Summary

| Metric | Value |
|--------|-------|
| Total specs | 25 |
| Specs modified | 13 |
| Total fixes applied | 133 |
| Validation warnings remaining | **0** |
| Validation errors remaining | **0** |

---

## Fix Categories

### Category 1 — Swagger 2.x Root/Operation-Level Residue (15 fixes)

Removed `schemes`, `consumes`, `produces` from root and operation levels.

| File | Fields Removed |
|------|---------------|
| `data/account-aggregator-v1.json` | `schemes` |
| `payments/billpay-v2/mobile-prepaid-recharge.json` | `schemes`, `consumes`, `produces` (root + operations) |

**Script:** `fix-oas-strict.js`

---

### Category 2 — Invalid Response Keys (47 fixes)

Merged verbose response keys like `"400 Invalid Report Id"` into standard HTTP status codes with named examples.

| File | Fixes |
|------|-------|
| `data/insights.json` | 21 |
| `payments/billpay-v2/api-integration.json` | 20 |
| `payments/billpay-v1/api-integration.json` | 5 |
| `data/gst.json` | 1 (`"default no additional address"` → `"default"`) |

**Before:**
```json
"400 Invalid Report Id": {
  "description": "...",
  "content": { "application/json": { "schema": { ... } } }
}
```

**After:**
```json
"400": {
  "description": "Bad request",
  "content": {
    "application/json": {
      "schema": { ... },
      "examples": {
        "Invalid Report Id": { "value": { ... } }
      }
    }
  }
}
```

**Script:** `fix-oas-strict.js`

---

### Category 3 — Swagger 2.x Parameter Style (13 fixes)

Converted parameters with top-level `type` to OAS 3.x `schema: { type }` format.

| File | Fixes |
|------|-------|
| `payments/billpay-v2/mobile-prepaid-recharge.json` | 12 |
| `payments/billpay-v2/pre-built-screens.json` | 1 |

**Script:** `fix-oas-strict.js`

---

### Category 4 — Non-Standard Schema Fields (3 fixes)

Removed fields not in the OAS 3.x Schema Object specification.

| File | Field | Action |
|------|-------|--------|
| `data/bav/reverse-penny-drop.json` | `summary` on schema | Removed |
| `payments/bbps.json` | `decription` (typo) | Renamed to `description` |
| `payments/upi-deeplinks.json` | `decription` (typo) | Renamed to `description` |

**Scripts:** `fix-oas-strict.js`, `fix-remaining.js`

---

### Category 5 — `in:body` Parameters → `requestBody` (5 fixes)

Converted Swagger 2.x `in: body` parameters to OAS 3.x `requestBody` objects.

| File | Endpoints Converted |
|------|-------------------|
| `payments/billpay-v2/mobile-prepaid-recharge.json` | `/fetch-operator-details`, `/fetch-plans`, `/recharge/request`, `/recharge/status`, `/recharge/validate` |

**Before:**
```json
"parameters": [{
  "in": "body",
  "name": "body",
  "required": true,
  "schema": { ... }
}]
```

**After:**
```json
"requestBody": {
  "required": true,
  "content": {
    "application/json": {
      "schema": { ... }
    }
  }
}
```

**Script:** `fix-remaining.js`

---

### Category 6 — `descriiption` Typo in Nested Schema (1 fix)

A double-'i' typo (`descriiption`) deep inside a nested schema property caused Mintlify to reject the entire `requestBody` with a cascade failure.

| File | Location |
|------|----------|
| `payments/billpay-v2/mobile-prepaid-recharge.json` | `/fetch-operator-details` requestBody nested property |

**Script:** `fix-deep-schema-fields.js`

---

### Category 7 — Array-Form `items` (1 fix)

OAS 3.0.x requires `items` to be a single Schema Object. Tuple-style array was converted to single schema with example array.

| File | Location |
|------|----------|
| `payments/billpay-v2/mobile-prepaid-recharge.json` | `/fetch-plans` requestBody `billParameters.items` |

**Before:**
```json
"items": [
  { "properties": { "name": { ... }, "value": { ... } } },
  { "properties": { "name": { ... }, "value": { ... } } }
]
```

**After:**
```json
"items": { "properties": { "name": { ... }, "value": { ... } } },
"example": [{ "name": "...", "value": "..." }, { "name": "...", "value": "..." }]
```

**Script:** `fix-items-array.js`

---

### Category 8 — Composite `allOf` Anti-Pattern (48 fixes)

Schemas mixing `allOf` with `properties`/`required`/`type` at the same level violate strict OAS 3.0 validation. Moved structural fields into a new `allOf` member.

| File | Fixes |
|------|-------|
| `payments/bbps.json` | 24 |
| `payments/upi-deeplinks.json` | 21 |
| `data/insights-v2.json` | 3 |

**Before:**
```json
{
  "type": "object",
  "required": ["data"],
  "allOf": [{ "$ref": "#/components/schemas/baseResponse" }],
  "properties": { "data": { "$ref": "#/components/schemas/someSchema" } }
}
```

**After:**
```json
{
  "allOf": [
    { "$ref": "#/components/schemas/baseResponse" },
    {
      "type": "object",
      "required": ["data"],
      "properties": { "data": { "$ref": "#/components/schemas/someSchema" } }
    }
  ]
}
```

**Script:** `fix-allof-composite.js`

---

### Category 9 — Array-Form `type` (2 fixes)

OAS 3.0.x requires `type` to be a single string. Array-form `type: ["object", "null"]` converted to `type: "object"` with `nullable: true`.

| File | Location | Original | Fixed |
|------|----------|----------|-------|
| `mobile-prepaid-recharge.json` | `/recharge/request` resp `data.error` | `["object", "null"]` | `"object"` + `nullable: true` |
| `mobile-prepaid-recharge.json` | `/recharge/status` resp `data.error` | `["string", "null"]` | `"string"` + `nullable: true` |

**Script:** `fix-array-type.js`

---

### Category 10 — Missing Response `description` (6 fixes)

OAS 3.x requires every Response Object to have a `description` field.

| File | Fixes |
|------|-------|
| `data/bav/penny-drop.json` | 1 (`default` response) |
| `data/esign.json` | 5 (`default` and `200` responses) |

**Script:** `fix-response-normalization.js`

---

## Files Modified

| # | File | Categories | Total Fixes |
|---|------|-----------|-------------|
| 1 | `payments/billpay-v2/mobile-prepaid-recharge.json` | 1, 3, 5, 6, 7, 9 | 33 |
| 2 | `payments/bbps.json` | 4, 8 | 25 |
| 3 | `data/insights.json` | 2 | 21 |
| 4 | `payments/upi-deeplinks.json` | 4, 8 | 22 |
| 5 | `payments/billpay-v2/api-integration.json` | 2 | 20 |
| 6 | `payments/billpay-v1/api-integration.json` | 2 | 5 |
| 7 | `data/esign.json` | 10 | 5 |
| 8 | `data/insights-v2.json` | 8 | 3 |
| 9 | `data/bav/reverse-penny-drop.json` | 4 | 1 |
| 10 | `data/account-aggregator-v1.json` | 1 | 1 |
| 11 | `data/gst.json` | 2 | 1 |
| 12 | `payments/billpay-v2/pre-built-screens.json` | 3 | 1 |
| 13 | `data/bav/penny-drop.json` | 10 | 1 |

---

## Scripts Created

All scripts are deterministic, idempotent, and process all spec files under `api-references/`.

| Script | Purpose |
|--------|---------|
| `scripts/scan-oas-issues.js` | Scan: Swagger residue, invalid response keys, param issues |
| `scripts/scan-nonstandard-fields.js` | Scan: non-standard schema fields |
| `scripts/scan-response-shapes.js` | Scan: response structure compliance |
| `scripts/scan-array-type.js` | Scan: array-form `type` fields |
| `scripts/fix-oas-strict.js` | Fix: categories 1–4 (77 fixes) |
| `scripts/fix-remaining.js` | Fix: `in:body` → `requestBody`, description typos |
| `scripts/fix-deep-schema-fields.js` | Fix: deep nested schema field typos |
| `scripts/fix-items-array.js` | Fix: array-form `items` → single schema |
| `scripts/fix-allof-composite.js` | Fix: `allOf` + `properties` composite pattern |
| `scripts/fix-array-type.js` | Fix: array-form `type` → single string + `nullable` |
| `scripts/fix-response-normalization.js` | Fix: missing `description`, Swagger-style responses |

---

## Validation Confirmation

```
$ npx mintlify dev
→ Server running
→ 0 warnings
→ 0 errors
→ All 25 OpenAPI specs validated successfully
```

---

## Files Unchanged (12 specs — already compliant)

- `data/aadhar-lite.json`
- `data/account-aggregator.json`
- `data/digilocker.json`
- `data/ekyc.json`
- `data/insights-v1.json`
- `data/match-apis/name-match.json`
- `data/pan.json`
- `data/uli.json`
- `payments/billpay.json`
- `payments/umap.json`
- `payments/whatsapp-collect.json`
- `payments/billpay-v1/pre-built-screens.json`
