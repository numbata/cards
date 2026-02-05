# B09: Event Listener Mismatch Causes Memory Leak

**Severity:** Medium
**Type:** Bug - Memory Leak
**File:** `dataHomepage/LiveTable.jsx` (lines 188-195)

## Description

The `LivetableRefresh` event listener is added on `window` but the cleanup function removes it from `document`. Since these are different event targets, the cleanup function never actually removes the listener, causing a memory leak where every mount/unmount of a `LiveTable` adds a persistent event handler on `window`.

```javascript
useEffect(() => {
    window.addEventListener("LivetableRefresh",  refresh);
    return () => {
      document.removeEventListener("LivetableRefresh",  refresh);  // Wrong target!
    };
  }, [entryType]);
```

## Impact

Memory leak that grows over time as LiveTable components mount and unmount. Each leaked handler also fires on refresh events, causing unnecessary re-renders and potential performance degradation.

## Possible Solutions

1. **Fix the target** -- Change `document.removeEventListener` to `window.removeEventListener`.

## Estimated Time to Fix

5 minutes (single word change).
