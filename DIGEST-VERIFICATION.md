# Daily Digest Engine — Verification

## 1) Confirmation: Digest Persists Per Day

- **Storage key:** `jobTrackerDigest_{YYYY-MM-DD}` (e.g. `jobTrackerDigest_2026-02-18`)
- **Behaviour:** One digest per calendar day; existing digest for the same day is reused instead of regenerating.
- **Contents:** Top 10 jobs sorted by matchScore (desc), then postedDaysAgo (asc)

---

## 2) Verification Steps

### Generate digest

1. Set preferences at `/settings` (role keywords, locations, mode, experience, skills).
2. Go to `/digest`.
3. Click **"Generate Today's 9AM Digest (Simulated)"**.
4. Confirm the digest card appears with up to 10 jobs (title, company, location, experience, match score, Apply button).
5. Confirm the header: **"Top 10 Jobs For You — 9AM Digest"**.
6. Confirm today’s date is shown.
7. Confirm the footer: **"This digest was generated based on your preferences."**
8. Confirm the demo note: **"Demo Mode: Daily 9AM trigger simulated manually."**

### Refresh page

1. Refresh the page while on `/digest`.
2. The digest should still be visible.
3. It should load from localStorage; the Generate button should not need to be clicked again.

### Persistence

1. Generate a digest.
2. Go to another route (e.g. Dashboard).
3. Return to Digest.
4. The same digest should still be displayed.

### Copy to clipboard

1. Generate a digest.
2. Click **"Copy Digest to Clipboard"**.
3. Paste into a text editor.
4. Expect plain text with job list, dates, and Apply URLs.

### Email draft

1. Generate a digest.
2. Click **"Create Email Draft"**.
3. The default mail client should open.
4. Subject should be: **"My 9AM Job Digest"**.
5. Body should contain the digest text.

### No preferences

1. Clear localStorage or open in an incognito window.
2. Go to `/digest` without setting preferences.
3. Expect: **"Set preferences to generate a personalized digest."**
4. The Generate button should not appear.

### No matches

1. Set preferences that match no jobs (e.g. impossible keyword).
2. Generate digest (if the system produces a digest with 0 jobs).
3. Expect: **"No matching roles today. Check again tomorrow."**
