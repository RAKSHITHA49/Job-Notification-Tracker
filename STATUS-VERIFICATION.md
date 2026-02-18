# Job Status Tracking — Verification

## 1) Confirmation: Status Persists After Refresh

- **Storage:** `jobTrackerStatus` — object mapping `{ [jobId]: status }`
- **Status updates history:** `jobTrackerStatusUpdates` — array of `{ jobId, title, company, status, date }` (last 20)
- **Default:** No status → "Not Applied"
- **Clearing localStorage:** All status resets cleanly (no fallback, empty object)

---

## 2) Confirmation: Filter Logic Works

- Status filter combines with existing filters using **AND** logic
- Filters: keyword, location, mode, experience, source, salary, **status**, showMatchesOnly
- Sort options unchanged: Latest, Oldest, Match Score, Salary

---

## 3) Verification Steps

### Change status

1. Go to **Dashboard** or **Saved**
2. On any job card, change the **Status** dropdown from "Not Applied" to **Applied**
3. Toast appears: "Status updated: Applied"
4. Status badge/select shows blue styling

### Refresh

1. Refresh the page
2. The job card still shows **Applied** (or whatever status was set)
3. Status persists from localStorage

### Filter by status

1. Set 2–3 jobs to **Applied** and 1 to **Rejected**
2. In the filter bar, select **Applied** from the status dropdown
3. Only jobs with status **Applied** are shown
4. Select **Rejected** — only rejected jobs appear
5. Select **All status** — all jobs reappear

### Digest — Recent Status Updates

1. Change status on a job to **Applied**, **Rejected**, or **Selected**
2. Go to **Digest**
3. Confirm **"Recent Status Updates"** section shows:
   - Job title
   - Company
   - Status (with badge color)
   - Date changed

---

## 4) Badge Colors

| Status      | Color   |
|-------------|---------|
| Not Applied | Neutral (grey) |
| Applied     | Blue    |
| Rejected    | Red     |
| Selected    | Green   |
