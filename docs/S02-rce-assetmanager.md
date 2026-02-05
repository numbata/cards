# S02: RCE via new Function() in Asset Manager

**Severity:** Critical
**Type:** Security - Remote Code Execution
**File:** `assetManager.jsx` (line 156)

## Description

The `loadModule` function fetches remote JavaScript from URLs resolved via an assets JSON manifest and executes the response body through `new Function()`. This is the core dynamic module loading mechanism for the entire application. There is no subresource integrity verification. If an attacker can modify assets on the server or intercept the request, they can execute arbitrary code in the user's browser session.

```javascript
var returnVal = new Function("module", "exports", remoteComponentSrc + "\nreturn module.exports || exports;")(module, module.exports);
```

## Impact

Full JavaScript execution in the user's browser. Since this is the main module loader, compromising it affects every dynamically loaded component in the application.

## Possible Solutions

1. **Switch to Webpack code splitting** -- Use `import()` dynamic imports instead of fetching and eval-ing scripts manually.
2. **Add SRI verification** -- Compute and store hashes for all asset bundles, verify before execution.
3. **Use a strict CSP** -- Block `unsafe-eval` to prevent `new Function()` execution entirely.

## Estimated Time to Fix

4-8 hours (replacing the module loading mechanism requires careful testing of all dynamically loaded components).
