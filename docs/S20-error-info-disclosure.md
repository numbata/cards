# S20: Error Messages Reveal Internal Information

**Severity:** Low
**Type:** Security - Information Disclosure
**File:** `VariantFilesContainer.jsx` (line 189), `BioportalApiKey.jsx` (line 91)

## Description

Multiple locations expose raw HTTP error status codes and status text to users. While not directly exploitable, this information aids attackers in understanding the backend infrastructure and finding vulnerabilities.

```javascript
// VariantFilesContainer.jsx
setError(response.status + " " + response.statusText);

// BioportalApiKey.jsx
console.error("Error creating BioportalApiKey node: " + error);
```

## Impact

Assists attackers in reconnaissance by revealing backend technology, error patterns, and internal endpoints.

## Possible Solutions

1. **Use generic error messages** -- Show user-friendly messages like "An error occurred. Please try again."
2. **Log details only in development** -- Use `process.env.NODE_ENV` to control error verbosity.
3. **Remove sensitive console.error calls** -- Avoid logging internal details in production.

## Estimated Time to Fix

1 hour (replace specific error messages with generic ones across affected files).
