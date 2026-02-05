# B14: Missing useMemo Dependency on questionnaireIds

**Severity:** Medium
**Type:** Bug - React Anti-Pattern
**File:** `patient-portal/QuestionnaireSet.jsx` (lines 238-240)

## Description

The `useMemo` dependency array is `[crtStep]`, but the computation also reads `questionnaireIds?.length`. If `questionnaireIds` changes while `crtStep` stays the same, the memoized value will be stale, potentially showing the wrong screen type.

```javascript
const screenType = useMemo(() => {
    return crtStep >= 0 && crtStep < questionnaireIds?.length ? "survey" : "screen";
  }, [crtStep]);
```

## Impact

The screen type ("survey" vs "screen") may be incorrect after questionnaire IDs are loaded or changed, potentially showing the wrong interface to the patient.

## Possible Solutions

1. **Add missing dependency** -- Change dependency array to `[crtStep, questionnaireIds]`.

## Estimated Time to Fix

5 minutes (add the missing dependency).
