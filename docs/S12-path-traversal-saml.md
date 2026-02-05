# S12: Path Traversal via Unsanitized SAML Domain

**Severity:** Medium
**Type:** Security - Path Traversal
**File:** `login/LoginForm.js` (line 98)

## Description

The domain part of the user-entered email address is directly interpolated into a URL path without sanitization or encoding. While the server should reject invalid paths, this could potentially be used for path traversal attacks.

```javascript
let remoteDomain = username.split("@")[1];
fetch(window.location.origin + "/apps/cards/SAMLDomains/" + remoteDomain + ".json")
```

A user entering `user@../../../etc/passwd` as a username would cause a fetch to `/apps/cards/SAMLDomains/../../../etc/passwd.json`.

## Impact

Potential access to arbitrary server resources through path traversal. The `.json` suffix limits exploitability but some servers may still resolve traversal paths.

## Possible Solutions

1. **Validate as domain name** -- Check remoteDomain against a domain regex pattern before use.
2. **URL-encode the value** -- Use `encodeURIComponent(remoteDomain)` to prevent path traversal characters.
3. **Use an allowlist** -- Only allow known SAML domain values.

## Estimated Time to Fix

30 minutes (add input validation or URL encoding).
