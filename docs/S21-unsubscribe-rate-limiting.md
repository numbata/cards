# S21: Unsubscribe Endpoint Lacks Rate Limiting

**Severity:** Low
**Type:** Security - Enumeration
**File:** `patient-portal/Unsubscribe.jsx` (lines 72, 115)

## Description

The unsubscribe endpoint is called with a `patient` parameter directly from the URL. There is no client-side throttling or confirmation step before the initial GET request, and the patient identifier comes directly from the URL.

```javascript
fetch("/Survey.unsubscribe" + (patient ? `?patient=${patient}` : ""), { method: 'GET' })
```

## Impact

If the `patient` parameter is a guessable identifier, an attacker could enumerate patient IDs by observing different response behaviors. This is primarily a server-side concern but client-side mitigation can help.

## Possible Solutions

1. **Add server-side rate limiting** -- Implement rate limiting on the unsubscribe endpoint (primary mitigation).
2. **Use opaque tokens** -- Replace guessable patient IDs with cryptographic tokens.
3. **Add confirmation step** -- Require user confirmation before sending the unsubscribe request.

## Estimated Time to Fix

1-2 hours (add confirmation dialog client-side; server-side rate limiting is a separate backend task).
