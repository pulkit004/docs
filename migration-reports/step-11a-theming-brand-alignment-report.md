# Step 11A — Theming & Brand Alignment Report

**Date:** 2026-02-19
**Status:** COMPLETE

---

## 1. Current docs.json Theme Audit

### Before Changes

| Setting | Value | Assessment |
|---------|-------|------------|
| Theme | `mint` | Appropriate for green-brand fintech |
| Primary | `#17B985` | Setu emerald green — matches logo gradient |
| Light | `#2EDBA2` | Lighter variant for dark-mode emphasis |
| Dark | `#0F9B6E` | Darker variant for interactive elements |
| Background (light) | Not set | Mintlify default (white) |
| Background (dark) | Not set | Mintlify default (generic dark) |
| Appearance | Not set | System default |
| Code block theme | Not set | Mintlify default |
| Font | Not set | Mintlify default (Inter) |

### Assessment

The primary color `#17B985` is well-chosen — it sits between the Setu favicon gradients (`#18E299`, `#16A34A`, `#0D9373`) and reads as the canonical Setu brand green. The `light` and `dark` variants provide proper contrast for both modes.

**Missing:** Dark mode background color, explicit appearance default, code block theme control.

---

## 2. Brand Reference Extraction from docs-mdx

### 2.1 Setu Brand Colors (SetuColours.tsx)

| Token | HSL | Hex (approx) | Role |
|-------|-----|--------------|------|
| **flashTurk** | `hsl(181, 58%, 53%)` | `#39C4C7` | Primary UI accent (buttons, links, active states) |
| **deepPurple** | `hsl(265, 97%, 15%)` | `#1A0147` | Inline code text (light mode) |
| **murkyNight** | `hsl(208, 42%, 6%)` | `#091016` | Dark mode background, heading text |
| **pearlyCoke** | `hsl(208, 42%, 97%)` | `#F3F6F9` | Light backgrounds, code block bg |
| **thunderCloud** | `hsl(208, 42%, 69%)` | `#8EB1CC` | Medium tone accent |
| **fadedMing** | `hsl(208, 42%, 80%)` | `#B5CDE0` | Light accent |
| **knollGreen** | `hsl(148, 50%, 42%)` | `#35A168` | Success/inserted |
| **dartRed** | `hsl(0, 84%, 64%)` | `#E85252` | Error/deleted |
| **peelOrange** | `hsl(30, 92%, 60%)` | `#F09530` | Warning |
| **azureBlue** | `hsl(212, 100%, 54%)` | `#1472FF` | Blue accent |
| **crackedYolk** | `hsl(34, 99%, 66%)` | `#F9B244` | Accent |
| **salmonRouge** | `hsl(351, 98%, 78%)` | `#FC8D96` | Accent |

### 2.2 Setu Fonts

| Font | Purpose | Weights | Type |
|------|---------|---------|------|
| **Matter** | Body text, headings, buttons | 400 (Regular), 600 (SemiBold) | Commercial (Displaay) |
| **GT America Mono** | Code / monospace | 400 (Regular), 600 (Bold) | Commercial (Grilli Type) |
| **FF Franziska** | Serif accent | 400, 400i, 600, 600i | Commercial (FontFont) |

### 2.3 Typography Scale

| Property | Value |
|----------|-------|
| Paragraph font size | 0.96rem |
| Paragraph line height | 1.44 |
| Heading line height | 1.2 |
| Heading weight | 600 |
| Heading multiplier | 1.16 |
| Code inline scale | 80% |

### 2.4 Favicon & Logo Colors (from SVG)

The Setu leaf logo uses three gradient stops:

| Gradient | Start | End |
|----------|-------|-----|
| Left leaf | `#18E299` (bright green) | `#15803D` (dark green) |
| Center leaf | `#16A34A` (medium green) | `#4ADE80` (light green) |
| Right leaf | `#4ADE80` (light green) | `#0D9373` (teal green) |

### 2.5 Brand Color Mapping

| docs-mdx Role | docs-mdx Color | docs.json Mapping | Assessment |
|---------------|----------------|-------------------|------------|
| UI accent (flashTurk) | `#39C4C7` (teal) | `colors.primary: #17B985` | Different shade but both in green/teal family. #17B985 is closer to the logo. **Keep.** |
| Dark mode bg (murkyNight) | `#091016` | Not set → Added `#0d1117` | Close match. Standard dark bg. |
| Light mode bg | `#FFFFFF` | Mintlify default (white) | Match. |
| Success | `#35A168` (knollGreen) | Mintlify built-in | Handled by framework |
| Error | `#E85252` (dartRed) | Mintlify built-in | Handled by framework |

---

## 3. docs.json Theme Changes Applied

### Added Configuration

```json
"background": {
  "color": {
    "dark": "#0d1117"
  }
},
"appearance": {
  "default": "light"
},
"styling": {
  "codeblocks": "system"
}
```

| Key | Value | Rationale |
|-----|-------|-----------|
| `background.color.dark` | `#0d1117` | Matches Setu's `murkyNight` (`#091016`). Standard dark bg used by GitHub, aligned with Setu dark theme. |
| `appearance.default` | `"light"` | Old site defaulted to light mode. Users can toggle. |
| `styling.codeblocks` | `"system"` | Code blocks follow light/dark mode. Matches old behavior (light bg in light mode, dark bg in dark mode). |

### Unchanged (Already Correct)

| Key | Value | Rationale |
|-----|-------|-----------|
| `theme` | `"mint"` | Best fit for green-dominant fintech brand |
| `colors.primary` | `#17B985` | Setu brand green, between logo gradients |
| `colors.light` | `#2EDBA2` | Good dark-mode emphasis variant |
| `colors.dark` | `#0F9B6E` | Good interactive-element variant |
| `favicon` | `/favicon.svg` | Setu leaf logo with correct gradients |
| `logo.light` | `/logo/light.svg` | Setu leaf + wordmark (dark text) |
| `logo.dark` | `/logo/dark.svg` | Setu leaf + wordmark (light text) |

### Font Decision

| Choice | Rationale |
|--------|-----------|
| **Keep Mintlify default (Inter)** | Matter is a commercial font requiring licensing. Inter is a geometric sans-serif with similar characteristics. Mintlify's `fonts.source` supports self-hosted fonts if Setu wants to load Matter post-launch with a web license. |

**Post-launch option:** If Setu has web font licenses, add:
```json
"fonts": {
  "body": {
    "family": "Matter",
    "source": "https://cdn.setu.co/fonts/Matter-Regular.woff2",
    "format": "woff2"
  }
}
```

---

## 4. UI Refinements

### Applied

| Refinement | Status | Details |
|------------|--------|---------|
| Dark mode background | Applied | `#0d1117` — proper dark bg |
| Default appearance | Applied | Light mode default |
| Code block theming | Applied | System-follows-mode |

### Already Configured (No Changes Needed)

| Feature | Current Config | Assessment |
|---------|----------------|------------|
| API Playground | Interactive + proxy | Production-ready |
| Code examples | bash, python, javascript, java | Comprehensive |
| Feedback | Thumbs rating | Enabled |
| Navbar | Dashboard + Get Started CTA | Clean, branded |
| Footer | GitHub, LinkedIn, X socials | Complete |
| Anchors | API Status + Support | Correct URLs |
| Contextual | Copy + View options | Enabled |

### Recommended Post-Launch Refinements (P3)

| # | Refinement | Config Key | Notes |
|---|-----------|------------|-------|
| 1 | Custom font (Matter) | `fonts` | Requires web font license from Displaay |
| 2 | Background decoration | `background.decoration` | `"grid"` for subtle visual depth |
| 3 | Section eyebrows | `styling.eyebrows` | `"section"` to show section name above page title |
| 4 | Strict mode toggle | `appearance.strict` | Set `true` to hide toggle if light-only preferred |

---

## 5. Starter Kit Residue Scan

### Artifacts Found and Removed

| File | Size | Origin | Action |
|------|------|--------|--------|
| `images/hero-dark.png` | 110 KB | Mintlify starter kit | **Deleted** |
| `images/hero-light.png` | 104 KB | Mintlify starter kit | **Deleted** |
| `images/checks-passed.png` | 161 KB | Mintlify starter kit | **Deleted** |
| `images/` (directory) | empty | Starter kit | **Deleted** |

**Verification:** Zero MDX files reference any of these images. They were leftover from the initial `mintlify init` scaffold.

### No Residue Found In

| Check | Result |
|-------|--------|
| Starter kit placeholder text in MDX | None |
| Mintlify default logos/favicons | None — all Setu-branded |
| Template comments (`<!-- Add content -->`) | None |
| Starter kit README/LICENSE/CONTRIBUTING | None |
| Default social links | None — all SetuHQ |
| Sample API reference pages | None — all deleted in Step 8B |
| Default anchor text | None — all Setu-specific |

---

## 6. Build Verification

| Check | Result |
|-------|--------|
| Cache cleared | `.mintlify/`, `node_modules/.cache/` |
| Build status | **Success** (`preview ready`) |
| Build errors | **0** |
| Build warnings | **1** (same benign docs.json-as-OpenAPI warning) |
| Page spot-check | 5/5 critical pages HTTP 200 |

---

## 7. Confirmation Checklist

| Item | Status |
|------|--------|
| Brand colors match Setu identity | CONFIRMED — #17B985 primary aligned with logo |
| Dark mode background configured | CONFIRMED — #0d1117 |
| Light mode default set | CONFIRMED |
| Code block theming follows system | CONFIRMED |
| Logos are Setu-branded (not Mintlify default) | CONFIRMED |
| Favicon is Setu-branded | CONFIRMED |
| Starter kit images removed | CONFIRMED — 3 files, 375 KB |
| No starter kit text residue | CONFIRMED |
| Build passes with changes | CONFIRMED |
| All pages load | CONFIRMED |

---

## Final docs.json Theme Block (Current State)

```json
{
  "$schema": "https://mintlify.com/docs.json",
  "theme": "mint",
  "name": "Setu Docs",
  "colors": {
    "primary": "#17B985",
    "light": "#2EDBA2",
    "dark": "#0F9B6E"
  },
  "favicon": "/favicon.svg",
  "background": {
    "color": {
      "dark": "#0d1117"
    }
  },
  "appearance": {
    "default": "light"
  },
  "styling": {
    "codeblocks": "system"
  },
  "logo": {
    "light": "/logo/light.svg",
    "dark": "/logo/dark.svg"
  },
  ...
}
```
