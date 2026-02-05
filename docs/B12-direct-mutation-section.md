# B12: Direct State Mutation in Section

**Severity:** Medium
**Type:** Bug - React Anti-Pattern
**File:** `questionnaire/Section.jsx` (lines 323-325)

## Description

The `newAnswers` object is mutated in place (modifying `ID_STATE_KEY` property) before being passed to `setRemovableAnswers`. If `newAnswers` is the same object as the current state, this is a direct mutation that React may not detect.

```javascript
onAddedAnswerPath={(newAnswers) => {
    newAnswers[ID_STATE_KEY] = newAnswers[ID_STATE_KEY] + 1;
    setRemovableAnswers(newAnswers);
}}
```

## Impact

React may not re-render because the reference hasn't changed, potentially causing the UI to show stale data or miss updates to removable answers in form sections.

## Possible Solutions

1. **Clone before mutating** -- `setRemovableAnswers({ ...newAnswers, [ID_STATE_KEY]: newAnswers[ID_STATE_KEY] + 1 })`.
2. **Use functional update** -- `setRemovableAnswers(prev => ({ ...prev, [ID_STATE_KEY]: prev[ID_STATE_KEY] + 1 }))`.

## Estimated Time to Fix

15 minutes (refactor to immutable update pattern).
