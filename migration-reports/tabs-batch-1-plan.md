# Tabs Batch 1 — Migration Plan

## Batch Selection Criteria

- All `payments/umap/notifications/*` files (1 Tabs group each)
- Consistent pattern: status-based tabs (initiated/successful/failed)
- ALL `####` headings in these files are former tab labels (no ambiguity)
- Low risk, high consistency

## Files in Batch 1

| # | File | Tab Count | Tab Labels |
|---|------|-----------|------------|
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

**Total: 10 files, 30 tab groups**

## Conversion Pattern

**Current state** (after Step 5 teardown):
```
#### Tab Label
  Content (HTML, code blocks, etc.)

#### Next Tab Label
  Content...
```

**Target state** (Mintlify native):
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

## Algorithm

1. Read each file
2. Identify all `#### ` headings (these are ALL tab labels in this batch)
3. Insert `<Tabs>` before the first `####` heading
4. Replace each `#### heading` with `<Tab title="heading">`
5. Insert `</Tab>` before each subsequent `<Tab>` and after last tab content
6. Close with `</Tabs>`

## Risks

- LOW: All files have identical structural patterns
- All `####` headings confirmed as tab labels (no pre-existing headings)
- Code blocks inside tabs are already properly fenced
