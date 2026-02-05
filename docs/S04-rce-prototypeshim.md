# S04: RCE via new Function() in Prototype Shim

**Severity:** Critical
**Type:** Security - Remote Code Execution
**File:** `pedigree/shims/prototypeShim.js` (lines 1034-1036)

## Description

The `evalResponse` method in the Prototype.js shim evaluates AJAX response text directly using `new Function()`. This is a legacy pattern from Prototype.js that allows server responses to be executed as JavaScript. Any compromise of the server endpoint or MITM attack on a request using this code path results in arbitrary code execution.

```javascript
return new Function('return (' + responseText + ')')();
return new Function(responseText)();
```

## Impact

Arbitrary code execution in the user's browser through any compromised pedigree-related server endpoint.

## Possible Solutions

1. **Replace with JSON.parse()** -- If the response is meant to be data, parse it as JSON instead of executing it as code.
2. **Remove evalResponse entirely** -- If no callers rely on JavaScript response evaluation, remove the method.
3. **Add response Content-Type validation** -- Only process responses with expected content types.

## Estimated Time to Fix

2-3 hours (need to trace all callers of evalResponse in the pedigree module to ensure safe replacement).
