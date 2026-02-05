# S18: Embedded View Uses Unsanitized URL Path

**Severity:** Medium
**Type:** Security - Input Validation
**File:** `embeddedView/index.jsx` (line 26)

## Description

The `EmbeddedView` component extracts a resource path directly from the URL pathname and passes it to `PrintPreview`. There is no validation or sanitization of this path. If `PrintPreview` uses this path to make fetch requests, an attacker could craft a URL to make the application request arbitrary server resources.

```javascript
const resourcePath = window.location.pathname.split("embedded.html")[1];
```

## Impact

Potential server-side request forgery (SSRF) or unauthorized resource access through crafted URLs.

## Possible Solutions

1. **Validate path format** -- Ensure the path matches expected patterns (e.g., starts with `/Forms/` or `/content/`).
2. **Sanitize path** -- Remove `..` sequences and normalize the path.
3. **Allowlist resources** -- Only allow embedding of known resource types.

## Estimated Time to Fix

30 minutes (add path validation regex).
