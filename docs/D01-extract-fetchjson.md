# D01: Extract fetchJson Utility for Response Check Pattern

**Severity:** Low
**Type:** Code Duplication - Utility Extraction
**File:** Primarily `login/ReLoginDialog.js` (utility target), affects 35+ files

## Description

The expression `response.ok ? response.json() : Promise.reject(response)` is repeated 55+ times across 35+ files. This is the single most duplicated code pattern in the codebase.

```javascript
.then((response) => response.ok ? response.json() : Promise.reject(response))
```

Heaviest files: VariantFilesContainer.jsx (5x), Subject.jsx (4x), ClinicDashboard.jsx (4x), ReferenceInput.jsx (4x), Form.jsx (3x).

## Impact

Increases maintenance burden. Any change to error handling behavior (e.g., adding logging, custom error types, or retry logic) requires modifying 55+ locations.

## Possible Solutions

1. **Create a `fetchJson()` utility** -- `export const fetchJson = (url, opts) => fetch(url, opts).then(r => r.ok ? r.json() : Promise.reject(r))`.
2. **Extend `fetchWithReLogin`** -- Add a `fetchJsonWithReLogin` variant that includes the response check.
3. **Create a custom hook** -- `useFetch` hook that handles the response check, loading state, and error state.

## Estimated Time to Fix

2-3 hours (create utility, find-and-replace across 55+ instances, verify no regressions).
