# Security Analysis Report: CARDS Aggregated Frontend

**Date:** 2026-02-05
**Scope:** `aggregated-frontend/src/main/frontend/src/` (~301 files, ~73K LOC)
**Stack:** React 19 + MUI 7 + React Router 7 + Webpack 5

---

## Executive Summary

Deep security review of the CARDS aggregated-frontend React source code. The application is a medical data collection platform -- a high-stakes context where security vulnerabilities could expose protected health information (PHI). **21 distinct findings** across 8 vulnerability categories, including 4 Critical and 7 High severity issues.

---

## CRITICAL (4 findings)

### S1: Remote Code Execution via `new Function()` in ExtensionPoint

**File:** `uiextension/ExtensionPoint.jsx`
**Line:** 87, 101
**Severity:** CRITICAL

```javascript
response.text().then( (text) => {
    return new Function(text)();
});
```

The `ExtensionPoint` component fetches a URL from the server (via the `/uixp` endpoint) and executes the entire response body via `new Function()`. No integrity check (SRI hash), no CSP enforcement, no URL allowlisting. If an attacker compromises the UIXP finder response (server-side vulnerability, cache poisoning, or MITM), they achieve full JavaScript execution in the client context.

Additionally, on line 101:
```javascript
setRenderedResponse((<div dangerouslySetInnerHTML={{ __html: text }}/>));
```
For `text/html` responses, fetched HTML is injected directly into the DOM without sanitization.

### S2: Remote Code Execution via `new Function()` in Asset Manager

**File:** `assetManager.jsx`
**Line:** 156
**Severity:** CRITICAL

```javascript
var returnVal = new Function("module", "exports", remoteComponentSrc + "\nreturn module.exports || exports;")(module, module.exports);
```

The `loadModule` function fetches remote JavaScript from URLs resolved via an assets JSON manifest, and executes the response body through `new Function()`. No subresource integrity verification. If an attacker can modify assets on the server or intercept the request, they can execute arbitrary code in the user's browser session.

### S3: Dynamic Code Execution from Questionnaire Definitions

**File:** `questionnaire/ComputedQuestion.jsx`
**Line:** 250
**Severity:** CRITICAL

```javascript
result = new Function(expressionArguments, parsedExpression)(...expressionValues);
```

The `ComputedQuestion` component takes an `expression` string from the questionnaire definition and evaluates it using `new Function()`. Anyone who can modify questionnaire definitions (including through potential IDOR or privilege escalation) can inject arbitrary JavaScript that executes in every patient's browser when they view the form. In a medical application, this could be used to exfiltrate PHI.

### S4: `new Function()` in Prototype Shim for AJAX Response Evaluation

**File:** `pedigree/shims/prototypeShim.js`
**Lines:** 1034-1036
**Severity:** CRITICAL

```javascript
return new Function('return (' + responseText + ')')();
// ...
return new Function(responseText)();
```

The `evalResponse` method evaluates AJAX response text directly using `new Function()`. Legacy pattern from Prototype.js. Any compromise of the server endpoint or MITM attack results in arbitrary code execution.

---

## HIGH (7 findings)

### S5: XSS via `dangerouslySetInnerHTML` in Vocabulary Details

**File:** `VocabularyDetails.jsx`
**Line:** 94
**Severity:** HIGH

```javascript
<Typography><span dangerouslySetInnerHTML={{ __html: vocabulary.description }} /></Typography>
```

Vocabulary descriptions from external sources (BioPortal) rendered as raw HTML without sanitization. Stored XSS vector.

### S6: XSS via `dangerouslySetInnerHTML` in Pedigree SVG Rendering

**File:** `questionnaire/PedigreeQuestion.jsx`
**Line:** 86
**Severity:** HIGH

```javascript
var image_div = <div className={classes.thumbnail} dangerouslySetInnerHTML={{ __html: displayedImage }}/>;
```

Pedigree SVG image injected into DOM as raw HTML. SVG content can contain embedded `<script>` tags and event handlers. If a malicious SVG payload is stored as a pedigree answer, it executes when any user views the pedigree.

### S7: XSS via `innerHTML` in Pedigree Save/Load Engine

**File:** `pedigree/saveLoadEngine.js`
**Line:** 32
**Severity:** HIGH

```javascript
var tempNode = document.createElement('div');
tempNode.innerHTML = data.replace(/&amp;/, '&');
```

Uses `innerHTML` assignment to unescape data. HTML parsing occurs during assignment, so script-triggering markup (e.g., `<img onerror=...>`) executes before `innerText` is read.

### S8: XSS via `innerHTML` in Pedigree Template Selector

**File:** `pedigree/view/templateSelector.js`
**Lines:** 48, 58
**Severity:** HIGH

```javascript
pictureBox.innerHTML = template.image;
pictureBox.innerHTML = '<table bgcolor=\'#FFFAFA\'><tr><td><br>&nbsp;' + pictureBox.description + '&nbsp;<br><br></td></tr></table>';
```

Template images and descriptions assigned directly to `innerHTML`. Classic DOM XSS pattern.

### S9: Open Redirect via URL Query Parameter in Login

**File:** `login/LoginForm.js`
**Lines:** 59, 83
**Severity:** HIGH

```javascript
let loginRedirectPath = () => {
    const currentPath = window.location.pathname.startsWith("/login") ? "/" : window.location.pathname;
    return new URLSearchParams(window.location.search).get("resource") || currentPath;
};
window.location = loginRedirectPath();
```

After successful login, user is redirected to the URL specified by the `resource` query parameter with no origin validation. Attacker can craft `/login?resource=https://evil.com/phishing`.

Same pattern in `login/RegistrationForm.js` line 186.

### S10: Authentication Token Exposed in URL Query Parameters

**File:** `patient-portal/PatientIdentification.jsx`
**Line:** 202
**Severity:** HIGH

```javascript
let auth_token = new URLSearchParams(window.location.search).get("auth_token");
```

Authentication tokens passed via URL query parameters. Visible in browser history, server access logs, Referer headers, browser extensions, and screen recordings. For a medical application handling PHI, tokens should use POST body, HTTP headers, or URL fragments.

Also in:
- `patient-portal/Unsubscribe.jsx` line 66
- `patient-portal/UnsubscribeLink.jsx` lines 25, 33

### S11: No CSRF Protection on Authentication and State-Changing Requests

**File:** `login/LoginForm.js`
**Lines:** 63-74
**Severity:** HIGH

Zero CSRF/XSRF tokens found across the entire frontend codebase. All POST requests lack CSRF protection. Affects:
- `LoginForm.js` -- `/j_security_check`
- `RegistrationForm.js` -- `/system/userManager/user.create.html`
- `PatientIdentification.jsx` -- `/Survey.validateCredentials`
- `BioportalApiKey.jsx` -- `/libs/cards/conf/BioportalApiKey`
- `GoogleApiKeyAdminPage.jsx` -- `/libs/cards/conf/GoogleApiKey`
- `Unsubscribe.jsx` -- `/Survey.unsubscribe`
- All `fetchWithReLogin` POST calls

Note: Backend (Apache Sling) may implement CSRF protection server-side via Sling Referrer Filter.

---

## MEDIUM (7 findings)

### S12: Unsanitized URL Parameter in SAML Domain Fetch

**File:** `login/LoginForm.js`
**Line:** 98

```javascript
let remoteDomain = username.split("@")[1];
fetch(window.location.origin + "/apps/cards/SAMLDomains/" + remoteDomain + ".json")
```

Domain part of user-entered email interpolated into URL path without sanitization or encoding. Potential path traversal vector.

### S13: JQL Injection via Insufficient Escaping

**File:** `escape.jsx`
**Lines:** 24-26

```javascript
export function escapeJQL(input) {
    return new String(input).replace(/'/g, "''");
}
```

Only handles single quotes by doubling them. Does not handle null bytes, Unicode escape sequences, or backslash escapes. Used in `VariantFilesContainer.jsx` for constructing SQL queries.

### S14: No Client-Side File Type/Size Validation

**Files:** `questionnaire/FileQuestion.jsx`, `components/DragAndDrop.jsx`

No file size limits, no file type restrictions enforcement on drag-and-drop path, no content validation. The `accept` prop on `<input>` is advisory only.

### S15: API Keys Managed in Plaintext

**Files:** `BioportalApiKey.jsx`, `GoogleApiKeyAdminPage.jsx`

API keys fetched, displayed, and sent in plaintext. Visible in DOM, network requests, and vulnerable to capture via XSS.

### S16: Source Maps Enabled in Webpack Configuration

**File:** `webpack.config.js`
**Line:** 54

```javascript
mode: 'development',
devtool: 'eval-cheap-module-source-map',
```

Defaults to development mode with eval-based source maps. Incompatible with strict CSP.

### S17: Patient PII Transmitted Without Application-Level Encryption

**File:** `patient-portal/PatientIdentification.jsx`
**Lines:** 172-177

MRN, Health Card Number, and DOB transmitted via standard POST. No application-level encryption for defense-in-depth.

### S18: Embedded View Uses Unsanitized Path from URL

**File:** `embeddedView/index.jsx`
**Line:** 26

```javascript
const resourcePath = window.location.pathname.split("embedded.html")[1];
```

Resource path extracted directly from URL without validation or sanitization.

---

## LOW (3 findings)

### S19: Weak Password Policy

**File:** `login/RegistrationForm.js`
**Lines:** 260-261

Only requires 8 character minimum. No complexity requirements for a medical application.

### S20: Error Messages Reveal Internal Information

**File:** `VariantFilesContainer.jsx`
**Line:** 189

Raw HTTP status codes and status text exposed to users.

### S21: Patient Portal Unsubscribe Lacks Rate Limiting

**File:** `patient-portal/Unsubscribe.jsx`
**Lines:** 72, 115

No client-side throttling; patient identifier from URL could enable enumeration.

---

## Summary Table

| # | Severity | Category | File | Line(s) |
|---|----------|----------|------|---------|
| S1 | CRITICAL | RCE / XSS | ExtensionPoint.jsx | 87, 101 |
| S2 | CRITICAL | RCE | assetManager.jsx | 156 |
| S3 | CRITICAL | RCE | ComputedQuestion.jsx | 250 |
| S4 | CRITICAL | RCE | prototypeShim.js | 1034-1036 |
| S5 | HIGH | XSS | VocabularyDetails.jsx | 94 |
| S6 | HIGH | XSS | PedigreeQuestion.jsx | 86 |
| S7 | HIGH | XSS | saveLoadEngine.js | 32 |
| S8 | HIGH | XSS | templateSelector.js | 48, 58 |
| S9 | HIGH | Open Redirect | LoginForm.js, RegistrationForm.js | 59/83, 186 |
| S10 | HIGH | Token Exposure | PatientIdentification.jsx + others | 202 |
| S11 | HIGH | CSRF | All POST endpoints | Multiple |
| S12 | MEDIUM | Path Traversal | LoginForm.js | 98 |
| S13 | MEDIUM | JQL Injection | escape.jsx | 25 |
| S14 | MEDIUM | File Upload | FileQuestion.jsx, DragAndDrop.jsx | Multiple |
| S15 | MEDIUM | Sensitive Data | BioportalApiKey.jsx, GoogleApiKeyAdminPage.jsx | Multiple |
| S16 | MEDIUM | Info Disclosure | webpack.config.js | 54 |
| S17 | MEDIUM | PII Exposure | PatientIdentification.jsx | 172-177 |
| S18 | MEDIUM | Path Injection | embeddedView/index.jsx | 26 |
| S19 | LOW | Weak Auth | RegistrationForm.js | 260-261 |
| S20 | LOW | Info Disclosure | VariantFilesContainer.jsx + others | Multiple |
| S21 | LOW | Enumeration | Unsubscribe.jsx | 72 |

---

## Recommendations

1. **Eliminate `new Function()` usage** (S1-S4). Replace with a safe expression evaluator (e.g., `mathjs` for computed expressions) or strict allowlist-based sandboxing.
2. **Sanitize all `dangerouslySetInnerHTML` and `innerHTML` usage** (S5-S8). Use DOMPurify before any raw HTML injection.
3. **Validate redirect URLs** (S9). Ensure `resource` parameter is a relative path or same-origin before redirecting.
4. **Implement CSRF protection** (S11). Add CSRF tokens or custom headers that trigger CORS preflight.
5. **Move auth tokens out of URL parameters** (S10). Use HTTP-only cookies, authorization headers, or URL fragments.
6. **Add client-side file upload validation** (S14). Enforce file type, size limits, and content validation.
