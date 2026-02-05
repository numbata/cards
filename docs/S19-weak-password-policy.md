# S19: Weak Password Policy in Registration

**Severity:** Low
**Type:** Security - Authentication
**File:** `login/RegistrationForm.js` (lines 260-261)

## Description

The password validation only requires a minimum of 8 characters with no additional complexity requirements. For a medical application handling PHI, this policy is insufficient.

```javascript
password: Yup.string("")
    .min(8, "Password must contain at least 8 characters")
    .required("Enter your password"),
```

## Impact

Weak passwords are susceptible to brute-force and dictionary attacks, potentially leading to unauthorized access to patient data.

## Possible Solutions

1. **Add complexity requirements** -- Require uppercase, lowercase, digits, and special characters via Yup regex validation.
2. **Add common password blocklist** -- Check against known compromised passwords (e.g., Have I Been Pwned top 1000).
3. **Add maximum length** -- Prevent DoS via extremely long passwords that are expensive to hash.
4. **Consider passphrase approach** -- Encourage longer passphrases over complex short passwords.

## Estimated Time to Fix

1 hour (add Yup validation rules and update error messages).
