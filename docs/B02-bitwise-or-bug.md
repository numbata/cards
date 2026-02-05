# B02: Bitwise OR Instead of Logical OR in SelectableAreaQuestion

**Severity:** High
**Type:** Bug - Operator Error
**File:** `questionnaire/SelectableAreaQuestion.jsx` (line 396)

## Description

Bitwise OR (`|`) is used instead of logical OR (`||`) when constructing the answer label for the "not applicable" option. Since the operands are strings, the bitwise OR coerces them to numbers (resulting in `NaN | NaN = 0`), so the answer label becomes `0` instead of the actual label or value text.

```javascript
answers={notApplicableChecked ?
    [[notApplicableOption.label | notApplicableOption.value, notApplicableOption.value]] : selection}
```

## Impact

When a user selects "Not Applicable" on a selectable area question, the answer label is stored as `0` instead of the correct text. This corrupts form data and displays incorrectly.

## Possible Solutions

1. **Change `|` to `||`** -- Replace the bitwise OR with logical OR operator.

## Estimated Time to Fix

5 minutes (single character change plus verification).
