# S10: Authentication Token Exposed in URL Query Parameters

**Severity:** High
**Type:** Security - Sensitive Data Exposure
**File:** `patient-portal/PatientIdentification.jsx` (line 202), `patient-portal/Unsubscribe.jsx` (line 66), `patient-portal/UnsubscribeLink.jsx` (lines 25, 33)

## Description

Authentication tokens for patient portal access are passed via URL query parameters. URL-based tokens appear in browser history, server access logs, Referer headers when navigating to external links, browser extensions that read URLs, and shared screen recordings/screenshots.

```javascript
let auth_token = new URLSearchParams(window.location.search).get("auth_token");
```

On `UnsubscribeLink.jsx` line 33, the token is also directly interpolated into an `href` without encoding:
```javascript
<FooterLink href={`/Survey.unsubscribe.html?${paramName}=${value}`}>
```

## Impact

For a medical application handling PHI, leaked authentication tokens could allow unauthorized access to patient records. Tokens in URLs are particularly dangerous because they persist in multiple locations beyond the user's control.

## Possible Solutions

1. **Use URL fragments** -- Pass tokens via hash fragments (`#token=...`) which are not sent in Referer headers or server logs.
2. **Use HTTP-only cookies** -- Set tokens as secure, HTTP-only cookies instead of URL parameters.
3. **Use POST-based token exchange** -- Submit tokens via POST request body instead of URL.
4. **Clear URL after reading** -- Use `history.replaceState()` to remove token from URL after reading it.

## Estimated Time to Fix

2-4 hours (requires coordination with backend token generation and validation).
