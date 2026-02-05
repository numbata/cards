# B07: Missing .catch() on Multiple Fetch Chains

**Severity:** High
**Type:** Bug - Unhandled Errors
**File:** `patient-portal/index.jsx` (lines 62-68), `patient-portal/ClinicDashboard.jsx` (lines 117-121, 133-142), `login/LoginForm.js` (lines 51-55)

## Description

Multiple fetch chains lack `.catch()` error handlers, causing unhandled promise rejections. When endpoints are unavailable, components silently fail or remain in permanent loading states.

```javascript
// patient-portal/index.jsx - no .catch()
useEffect(() => {
    fetch(CONFIG)
      .then((response) => response.ok ? response.json() : Promise.reject(response))
      .then((json) => { setAccessConfig(json); });
  }, []);
```

Also missing in:
- `ClinicDashboard.jsx` visit info fetch (lines 117-121)
- `ClinicDashboard.jsx` clinic mapping fetch (lines 133-142)
- `LoginForm.js` SAML domains fetch (lines 51-55)

## Impact

Unhandled promise rejections on network failures. Components remain in loading state indefinitely. In LoginForm, a network failure renders nothing at all since `singleStepEntry` stays `undefined`.

## Possible Solutions

1. **Add .catch() handlers** -- Add error handling with appropriate user feedback.
2. **Add fallback states** -- Set default/fallback values on error so components still render.
3. **Use try/catch with async/await** -- Refactor to async functions with try/catch for cleaner error handling.

## Estimated Time to Fix

1-2 hours (add catch handlers to all affected fetch chains with appropriate error state handling).
