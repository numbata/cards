# B06: No AbortController Usage in Entire Application

**Severity:** High
**Type:** Bug - Race Condition
**File:** All files with fetch calls (SubjectSelector.jsx, ClinicDashboard.jsx, LiveTable.jsx, etc.)

## Description

Zero `AbortController` usage across the entire codebase. All fetch and `fetchWithReLogin` calls lack request cancellation. In components with `useEffect` dependencies that trigger re-fetches, if the dependency changes while a fetch is in-flight, both old and new responses will try to set state. The old response may overwrite the new one, showing stale data.

Particularly dangerous in:
- `SubjectSelector.jsx` (lines 1044-1113) -- pagination changes trigger new fetches
- `ClinicDashboard.jsx` -- multiple chained fetches triggered by `clinicId` change
- `LiveTable.jsx` -- despite a `requestNumber` check, old fetches still complete fully

## Impact

Stale data displayed to users, potential data corruption if stale responses trigger state updates, and wasted network resources from uncancelled requests.

## Possible Solutions

1. **Add AbortController to useEffect hooks** -- Create controller in effect, pass signal to fetch, abort in cleanup.
2. **Use a fetch wrapper** -- Create a `useFetch` hook that handles cancellation automatically.
3. **Use React Query or SWR** -- Adopt a data fetching library that handles cancellation, caching, and deduplication.

## Estimated Time to Fix

4-8 hours (add AbortController to the most critical fetch paths; full coverage would take longer).
