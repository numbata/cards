# S17: Patient PII Lacks Application-Level Encryption

**Severity:** Medium
**Type:** Security - Sensitive Data Exposure
**File:** `patient-portal/PatientIdentification.jsx` (lines 172-177)

## Description

The patient identification form collects and transmits highly sensitive PHI (Medical Record Number, Health Card Number, Date of Birth) via a standard POST request. While HTTPS encrypts transport, there is no application-level encryption for defense-in-depth.

```javascript
let requestData = new FormData();
authToken && requestData.append("auth_token", authToken);
dob && requestData.append("date_of_birth", dob.toFormat(dateFormat));
mrn && requestData.append("mrn", mrn);
hc && requestData.append("health_card", hc);
```

## Impact

If HTTPS is misconfigured, terminated at a reverse proxy, or data passes through intermediate proxies that log POST bodies, this PHI is exposed. For healthcare applications subject to HIPAA or PHIPA regulations, defense-in-depth encryption is recommended.

## Possible Solutions

1. **Ensure HTTPS enforcement** -- Verify HSTS headers and TLS configuration as the primary control.
2. **Add field-level encryption** -- Encrypt sensitive fields client-side before transmission using the server's public key.
3. **Minimize data collection** -- Only collect the minimum necessary identifiers.

## Estimated Time to Fix

4-8 hours (if implementing field-level encryption; HTTPS verification is a separate infrastructure task).
