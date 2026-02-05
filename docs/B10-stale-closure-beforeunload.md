# B10: Stale Closure in saveDataWithCheckin Handler

**Severity:** Medium
**Type:** Bug - React Anti-Pattern
**File:** `questionnaire/Form.jsx` (lines 184-197)

## Description

The `beforeunload` event handler `saveDataWithCheckin` is registered inside a `useEffect` with dependency array `[isEdit]`. However, `saveDataWithCheckin` is defined inside the component and closes over `formNode`, `globalLoginDisplay`, `baseVersion`, and many other state variables. When these change, the event handler still holds stale references from the first render where `isEdit` became true.

```javascript
useEffect(() => {
    if (isEdit) {
      window.addEventListener("beforeunload", saveDataWithCheckin, true);
      return (() => {
        window.removeEventListener("beforeunload", saveDataWithCheckin, true);
      });
    }
  }, [isEdit]);
```

## Impact

When `beforeunload` fires after the user has been editing, the save function uses outdated state values. This could result in saving stale data, using wrong API endpoints, or failing silently.

## Possible Solutions

1. **Use a ref for the handler** -- Store `saveDataWithCheckin` in a ref that's always current.
2. **Add dependencies** -- Include all referenced variables in the dependency array (may cause excessive re-registration).
3. **Use useCallback with proper deps** -- Memoize the handler with correct dependencies.

## Estimated Time to Fix

1-2 hours (requires careful analysis of all captured variables and testing the save flow).
