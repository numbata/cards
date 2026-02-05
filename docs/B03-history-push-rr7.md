# B03: props.history.push Removed in React Router 7

**Severity:** High
**Type:** Bug - API Incompatibility
**File:** `questionnaire/Form.jsx` (line 777)

## Description

The `SessionExpiryWarningModal`'s `onExit` callback references `props.history.push("/")`, which does not exist in React Router 7. The component already uses `useNavigate()` hook (line 140), but this particular callback was not updated. This will crash at runtime when the user clicks "Save and exit" on the session expiry modal.

```javascript
onExit={() => props.history.push("/")}
```

## Impact

Runtime crash when a user's session expires and they attempt to save and exit. The user loses their work and sees a blank error screen.

## Possible Solutions

1. **Use navigate()** -- Replace `props.history.push("/")` with `navigate("/")` using the existing `useNavigate` hook.
2. **Use window.location** -- As a fallback, use `window.location.href = "/"` which always works.

## Estimated Time to Fix

15 minutes (replace with navigate() call and test the session expiry flow).
