# S13: JQL Injection via Insufficient Escaping

**Severity:** Medium
**Type:** Security - Injection
**File:** `escape.jsx` (lines 24-26), used in `VariantFilesContainer.jsx`

## Description

The `escapeJQL` function only handles single quotes by doubling them. It does not handle null bytes, Unicode escape sequences, or backslash sequences that some JCR/SQL2 parsers may interpret.

```javascript
export function escapeJQL(input) {
    return new String(input).replace(/'/g, "''");
}
```

Used in query construction:
```javascript
` WHERE s.'identifier'='${escapeJQL(file.subject.id)}'`
```

## Impact

If the JCR query parser processes additional escape sequences, an attacker could break out of the string literal and inject arbitrary query clauses.

## Possible Solutions

1. **Use parameterized queries** -- If the JCR API supports parameterized queries, use them instead of string interpolation.
2. **Enhance escaping** -- Add handling for backslashes, null bytes, and Unicode escapes.
3. **Input validation** -- Validate that identifiers match an expected format (e.g., UUID pattern) before use in queries.

## Estimated Time to Fix

1-2 hours (research JCR/SQL2 escape requirements, implement comprehensive escaping or switch to parameterized queries).
