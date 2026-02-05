# D09: Merge headerSection and footerSection Styles

**Severity:** Low
**Type:** Code Duplication - Style Consolidation
**File:** `questionnaire/QuestionnaireStyle.jsx` (lines 407-451)

## Description

`headerSection` and `footerSection` share 5 of 7 identical sub-properties, differing only in sticky positioning (`top: 0` vs `bottom: 0`) and padding direction (`paddingTop: 0` vs `paddingBottom: "0 !important"`).

## Impact

~15 lines of duplicated CSS-in-JS. Minor maintenance overhead.

## Possible Solutions

1. **Extract shared base** -- Create a `stickySection` base style and spread it into both:
   ```javascript
   const stickyBase = { "& > .MuiCollapse-wrapper": ..., ... };
   headerSection: { ...stickyBase, "&.cards-edit-section": { top: 0, paddingTop: 0 } },
   footerSection: { ...stickyBase, "&.cards-edit-section": { bottom: 0, paddingBottom: "0 !important" } },
   ```

## Estimated Time to Fix

15 minutes (extract base style and verify section rendering).
