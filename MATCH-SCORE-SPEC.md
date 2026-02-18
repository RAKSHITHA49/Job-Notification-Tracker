# Match Score Implementation — Verification

## 1) Confirmation: Scoring Rules Match Specification

| Rule | Points | Implementation |
|------|---------|----------------|
| Any roleKeyword in job.title (case-insensitive) | +25 | ✓ `titleLower.includes(kw)` |
| Any roleKeyword in job.description | +15 | ✓ `descLower.includes(kw)` |
| job.location in preferredLocations | +15 | ✓ `preferredLocations.includes(location)` |
| job.mode in preferredMode | +10 | ✓ `preferredMode.includes(mode)` |
| job.experience === experienceLevel | +10 | ✓ exact match |
| Overlap job.skills ∩ user.skills (any match) | +15 | ✓ substring/contains check |
| postedDaysAgo <= 2 | +5 | ✓ |
| source === LinkedIn | +5 | ✓ |
| Cap at 100 | — | ✓ `Math.min(100, score)` |

---

## 2) Match Score Calculation Logic

The score is computed per job against saved preferences:

1. **Role keywords** — Comma-separated terms (e.g. "React, SDE"). If any term appears in the job title → +25. If any term appears in the description → +15.

2. **Location** — If `job.location` is in the user’s preferred locations → +15.

3. **Mode** — If `job.mode` is in the user’s preferred modes → +10.

4. **Experience** — If `job.experience` equals the user’s experience level → +10.

5. **Skills overlap** — User skills and job skills are compared (case-insensitive, substring). If any pair overlaps → +15.

6. **Recency** — If posted ≤ 2 days ago → +5.

7. **Source** — If source is LinkedIn → +5.

Maximum score is capped at 100.

---

## 3) Verification Steps

### Example preference to test

1. Go to **Settings** (`#/settings`).
2. Use:
   - **Role keywords:** `React, SDE`
   - **Preferred locations:** Bangalore, Chennai (multi-select)
   - **Preferred mode:** Remote, Hybrid
   - **Experience level:** Fresher
   - **Skills:** React, JavaScript
   - **Min match score:** 40
3. Click **Save Preferences**.

### Expected match behavior

| Job | Expected score components | Expected score |
|-----|---------------------------|----------------|
| **Postman – React (1-3)** (Bangalore, Remote, LinkedIn, posted 0 days) | +25 (React in title) +15 (Bangalore) +10 (Remote) +15 (React in skills) +5 (≤2 days) +5 (LinkedIn) | **75** (amber) |
| **PhonePe – React (1-3)** (Bangalore, Hybrid, Indeed) | +25 +15 +10 +15 | **65** (amber) |
| **Flipkart – Frontend Intern** (Bangalore, Hybrid, Fresher, React in skills) | +15 (React in skills) +15 (Bangalore) +10 (Hybrid) +10 (Fresher) | **50** (neutral) |

### How to verify

1. **Banner** — With no preferences, dashboard shows: "Set your preferences to activate intelligent matching."
2. **Match badges** — After saving preferences, cards show Match: X with colors:
   - 80–100: green
   - 60–79: amber
   - 40–59: neutral
   - <40: grey
3. **Toggle** — Enable "Show only jobs above my threshold" and only jobs with score ≥ minMatchScore appear.
4. **Sort** — "Match Score" sorts by score descending; "Salary" sorts by first numeric value descending.
5. **Empty state** — With no matches, you see: "No roles match your criteria. Adjust filters or lower threshold."
