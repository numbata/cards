# B13: setInterval Leak in LoginForm

**Severity:** Medium
**Type:** Bug - Memory Leak
**File:** `login/LoginForm.js` (lines 126-131)

## Description

A `setInterval` is created inside a callback to poll for popup window closure. There is no cleanup if the `LoginForm` component unmounts before the popup closes. The interval continues running indefinitely, checking a potentially garbage-collected popup reference.

```javascript
let checkLoginTimer = setInterval(() => {
    if (loginPopup.closed === true) {
        clearInterval(checkLoginTimer);
        handleLogin?.(true);
    }
}, 1000);
```

## Impact

Leaked interval timers that persist after component unmount. The `handleLogin` callback may fire on an unmounted component, and the interval wastes CPU resources polling indefinitely.

## Possible Solutions

1. **Store timer ref and clear on unmount** -- Use a ref to store the timer ID and clear it in a useEffect cleanup.
2. **Use useEffect for the polling** -- Move the interval into a useEffect with proper cleanup.

## Estimated Time to Fix

30 minutes (refactor to use a ref and cleanup function).
