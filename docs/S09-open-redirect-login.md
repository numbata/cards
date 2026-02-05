# S09: Open Redirect via Login Resource Parameter

**Severity:** High
**Type:** Security - Open Redirect
**File:** `login/LoginForm.js` (lines 59, 83), `login/RegistrationForm.js` (line 186)

## Description

After successful login, the user is redirected to the URL specified by the `resource` query parameter. There is no validation that this URL is on the same origin. An attacker could craft a login URL like `/login?resource=https://evil.com/phishing` and after the user authenticates, they would be redirected to the attacker's site.

```javascript
let loginRedirectPath = () => {
    const currentPath = window.location.pathname.startsWith("/login") ? "/" : window.location.pathname;
    return new URLSearchParams(window.location.search).get("resource") || currentPath;
};
window.location = loginRedirectPath();
```

The same pattern exists in `RegistrationForm.js`:
```javascript
window.location = new URLSearchParams(window.location.search).get('resource') || '/';
```

## Impact

Facilitates phishing attacks. An attacker sends a victim a legitimate-looking login URL. After authentication, the victim is redirected to a malicious site that mimics the real application to steal additional credentials or sensitive data.

## Possible Solutions

1. **Validate URL is relative** -- Check that the resource parameter starts with `/` and does not contain `//` (which browsers interpret as protocol-relative URL).
2. **Validate same-origin** -- Parse the URL and verify the origin matches `window.location.origin`.
3. **Use an allowlist** -- Only redirect to known application paths.

## Estimated Time to Fix

1 hour (add validation function and apply to both LoginForm and RegistrationForm).
