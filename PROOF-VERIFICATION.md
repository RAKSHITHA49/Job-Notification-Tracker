# Proof & Submission System — Verification

## 1) Confirmation: Proof Validation Works

- **Route:** `/jt/proof` (Proof nav link; `#/proof` redirects to `#/jt/proof`)
- **Step Completion Summary:** 8 steps with Completed/Pending status
- **Artifact Inputs:** Lovable, GitHub, Deployed URLs — validated on blur
- **URL Validation:** `http:` or `https:` required; invalid URLs show error state
- **Storage:** `jobTrackerProofArtifacts` — `{ lovable, github, deployed }`
- **Copy Final Submission:** Copies formatted text to clipboard

---

## 2) Confirmation: Status Changes Only After Conditions Met

**Project status badge:**
- **Not Started** — No links, tests not all passed
- **In Progress** — Some links or tests done
- **Shipped** — All 3 links valid + all 10 tests passed

**Ship page:**
- Locked until: (1) all 10 test checklist items checked, (2) all 3 artifact links provided and valid
- When shipped: "Project 1 Shipped Successfully." (calm, no confetti)

---

## 3) Verification Steps

### Proof page

1. Go to **Proof** (`#/jt/proof`).
2. See "Project 1 — Job Notification Tracker".
3. See 8 steps (1–7 Completed, 8 Pending until all tests passed).
4. Enter invalid URL (e.g. `abc`) → blur → see "Enter a valid URL".
5. Enter valid URL (e.g. `https://example.com`) → blur → error clears.
6. Refresh → URLs persist.
7. Click **Copy Final Submission** → formatted text copied.

### Ship validation

1. With &lt; 10 tests or missing links → Ship shows locked state and status badge (Not Started or In Progress).
2. Complete all 10 tests and add 3 valid URLs.
3. Go to Ship → see "Shipped" badge and "Project 1 Shipped Successfully."

### Route compatibility

1. Visit `#/proof` → redirects to `#/jt/proof`.
