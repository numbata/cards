# S01: RCE via new Function() in ExtensionPoint

**Severity:** Critical
**Type:** Security - Remote Code Execution
**File:** `uiextension/ExtensionPoint.jsx` (lines 87, 101)

## Description

The ExtensionPoint component fetches a URL from the server via the `/uixp` endpoint and executes the entire response body via `new Function()`. There is no integrity check (SRI hash), no Content Security Policy enforcement, and no URL allowlisting. If an attacker compromises the UIXP finder response through a server-side vulnerability, cache poisoning, or man-in-the-middle attack, they achieve full JavaScript execution in the client context.

Additionally, for `text/html` content-type responses (line 101), the fetched HTML is injected directly into the DOM without any sanitization via `dangerouslySetInnerHTML`.

```javascript
// Line 87 - JavaScript execution
response.text().then((text) => {
    return new Function(text)();
});

// Line 101 - HTML injection
setRenderedResponse((<div dangerouslySetInnerHTML={{ __html: text }}/>));
```

## Impact

An attacker who can tamper with extension point content achieves arbitrary JavaScript execution in any authenticated user's browser session. In a medical application handling PHI, this could lead to:
- Exfiltration of patient health information
- Session hijacking
- Credential theft
- Data manipulation

## Possible Solutions

1. **Replace `new Function()` with a sandboxed loader** -- Use a Webpack dynamic import or a strict module allowlist that only loads known, pre-built bundles.
2. **Add Subresource Integrity (SRI) checks** -- Hash known extension scripts and verify before execution.
3. **Sanitize HTML responses with DOMPurify** -- For the `text/html` path, run content through DOMPurify before setting innerHTML.
4. **Implement Content Security Policy** -- Add CSP headers that restrict script sources and block `unsafe-eval`.

## Estimated Time to Fix

2-4 hours (requires architectural decision on sandboxing approach; the actual code change is small but testing the extension loading system is involved).
