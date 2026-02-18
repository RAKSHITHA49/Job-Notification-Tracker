# Built-In Test Checklist — Verification

## 1) Confirmation: Checklist Logic Implemented

- **Route:** `/jt/07-test` (navigate via `#/jt/07-test` or Test nav link)
- **Storage:** `jobTrackerTestChecklist` — object mapping `{ [itemId]: boolean }`
- **10 test items:** Each has checkbox + optional "How to test" tooltip (? icon with `title` on hover)
- **Test Result Summary:** "Tests Passed: X / 10" at top
- **Warning:** "Resolve all issues before shipping." when X < 10
- **Reset Test Status:** Button clears all checkboxes (resets localStorage)

---

## 2) Confirmation: /jt/08-ship Locked Until All Tests Checked

- **Route:** `/jt/08-ship` (Ship nav link)
- **When locked (fewer than 10 checked):**
  - Ship page shows: "Complete all 10 test checklist items to unlock Ship."
  - Link to go back to Test Checklist
  - Ship nav link has muted styling (`.kn-nav__link--locked`)
- **When unlocked (all 10 checked):**
  - Ship page shows: "All tests passed. Ready to ship."
  - Success message displayed

---

## 3) Verification Steps

### Confirm checklist works

1. Go to **Test** (`#/jt/07-test`).
2. See "Tests Passed: 0 / 10" and "Resolve all issues before shipping."
3. Check a few items (e.g. 3 of 10).
4. See "Tests Passed: 3 / 10".
5. Hover over the ? icon next to any item — tooltip shows "How to test" instructions.
6. Refresh the page — checked items remain checked (persisted in localStorage).

### Confirm Ship lock

1. With fewer than 10 items checked, click **Ship**.
2. See locked message: "Complete all 10 test checklist items to unlock Ship."
3. Click "Go to Test Checklist".
4. Check all 10 items.
5. Click **Ship** again.
6. See unlocked state: "All tests passed. Ready to ship."

### Confirm Reset Test Status

1. Check several items.
2. Click **Reset Test Status**.
3. All checkboxes clear.
4. "Tests Passed: 0 / 10" appears.
