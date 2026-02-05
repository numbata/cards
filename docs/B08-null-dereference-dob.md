# B08: Null Dereference Crash on dob.isValid

**Severity:** High
**Type:** Bug - Null Reference
**File:** `patient-portal/PatientIdentification.jsx` (line 169)

## Description

The `dob` state is initialized as `null` (line 111). Before the user enters any date, clicking the submit button calls `identify()` which checks `!dob.isValid`. Accessing `.isValid` on `null` throws a `TypeError`, crashing the component instead of showing a validation error.

```javascript
if (!dob.isValid || !mrn && !hc) {
    return null;
}
```

## Impact

The patient identification form crashes instead of showing a validation message when the user submits without entering a date of birth. The user sees a blank screen or error.

## Possible Solutions

1. **Add null check** -- Change to `if (!dob?.isValid || !mrn && !hc)` using optional chaining.
2. **Initialize with a default** -- Initialize dob state to a Luxon DateTime object instead of null.
3. **Add explicit validation** -- Check `if (!dob || !dob.isValid || ...)` with explicit null check.

## Estimated Time to Fix

10 minutes (add optional chaining operator).
