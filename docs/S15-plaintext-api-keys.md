# S15: API Keys Managed in Plaintext

**Severity:** Medium
**Type:** Security - Sensitive Data Exposure
**File:** `BioportalApiKey.jsx`, `GoogleApiKeyAdminPage.jsx`

## Description

Both BioPortal and Google API keys are fetched in plaintext from the server, displayed in plaintext in editable text fields, and sent in plaintext via POST to the server. The keys are visible in the DOM, in network requests, and could be captured by browser extensions or JavaScript injected through XSS vulnerabilities.

```javascript
// BioportalApiKey.jsx
request_data.append('key', customApiKey);
fetchWithReLogin(globalLoginDisplay, URL, { method: 'POST', body: request_data })
```

## Impact

API key compromise could lead to unauthorized usage of external services (BioPortal, Google APIs), potentially incurring costs or accessing restricted data.

## Possible Solutions

1. **Use password-type input** -- Display API keys in `<input type="password">` fields.
2. **Mask display** -- Show only last 4 characters of existing keys.
3. **Server-side proxy** -- Keep API keys server-side only and proxy requests through the backend.

## Estimated Time to Fix

1-2 hours (mask display and change input types; server-side proxy would be a larger refactor).
