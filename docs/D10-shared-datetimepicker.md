# D10: Extract Shared DateTimePicker Wrapper

**Severity:** Low
**Type:** Code Duplication - Component Extraction
**File:** `dataHomepage/ExportButton.jsx` (lines 253-275), `dataHomepage/FilterComponents/DateFilter.jsx` (lines 58-81)

## Description

Both components contain identical `<LocalizationProvider>` + `<DateTimePicker>` markup with the same `slotProps` configuration, including clearable field behavior and standard variant text field.

ExportButton even defines a local `getDatePicker()` helper that generates this markup, but it is not shared.

## Impact

~20 lines of duplicated component configuration. Style changes to date pickers must be updated in both locations.

## Possible Solutions

1. **Create shared `DateTimePickerField` component** -- Accept `label`, `value`, `onChange`, and `onClear` props.
2. **Move ExportButton's `getDatePicker()` to a shared utility** -- Export it from a common components file.

## Estimated Time to Fix

1 hour (create shared component, update both consumers, test date picker behavior).
