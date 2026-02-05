# S11: No CSRF Protection on State-Changing Requests

**Severity:** High
**Type:** Security - Cross-Site Request Forgery
**File:** All POST endpoints (LoginForm.js, RegistrationForm.js, PatientIdentification.jsx, BioportalApiKey.jsx, GoogleApiKeyAdminPage.jsx, Unsubscribe.jsx, all fetchWithReLogin POST calls)

## Description

Zero CSRF/XSRF tokens found across the entire frontend codebase. None of the POST requests include CSRF tokens or custom headers that would serve as CSRF protection. The `application/x-www-form-urlencoded` content type used in login requests is submittable by a regular HTML form, making CSRF attacks trivial.

Affected endpoints:
- `/j_security_check` (login)
- `/system/userManager/user.create.html` (registration)
- `/Survey.validateCredentials` (patient identification)
- `/libs/cards/conf/BioportalApiKey` (API key management)
- `/libs/cards/conf/GoogleApiKey` (API key management)
- `/Survey.unsubscribe` (patient unsubscribe)

Note: The backend (Apache Sling) may implement CSRF protection server-side via Sling Referrer Filter, but the frontend does not participate in any CSRF token scheme.

## Impact

An attacker can forge requests on behalf of authenticated users by tricking them into visiting a malicious page. This could lead to unauthorized actions including password changes, data modifications, or account manipulation.

## Possible Solutions

1. **Add CSRF tokens** -- Implement a synchronizer token pattern where the server generates tokens included in all state-changing requests.
2. **Use custom headers** -- Add `X-Requested-With: XMLHttpRequest` header to all fetch calls, which triggers CORS preflight for cross-origin requests.
3. **Switch to JSON content type** -- Use `application/json` for POST bodies, which cannot be submitted by plain HTML forms.
4. **Verify with backend team** -- Confirm if Sling Referrer Filter provides adequate protection before adding frontend tokens.

## Estimated Time to Fix

4-8 hours (requires backend coordination; if implementing token-based CSRF, need server-side token generation endpoint).
