# B01: setAuthToken Typo Breaks Patient Portal Auth

**Severity:** Critical
**Type:** Bug - Variable Name Typo
**File:** `patient-portal/PatientIdentification.jsx` (line 203)

## Description

A variable name typo causes `setAuthToken` to use the state variable `authToken` (initially `undefined`) instead of the local variable `auth_token` that contains the URL parameter value. This means token-based authentication for the patient portal is completely broken -- the token is read from the URL but never actually stored in state.

```javascript
let auth_token = new URLSearchParams(window.location.search).get("auth_token");
setAuthToken(authToken);  // BUG: should be auth_token, not authToken
```

The `identify()` function (line 173) then sends `authToken && requestData.append("auth_token", authToken)` which will never append the token since `authToken` remains `undefined`.

## Impact

Token-based authentication for the patient portal is fundamentally broken. Patients receiving authentication links via email cannot authenticate, completely blocking their access to surveys and questionnaires.

## Possible Solutions

1. **Fix the variable name** -- Change `setAuthToken(authToken)` to `setAuthToken(auth_token)`.

## Estimated Time to Fix

5 minutes (single character change plus verification).
