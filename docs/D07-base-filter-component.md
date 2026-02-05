# D07: Create Base Filter Component or HOC

**Severity:** Low
**Type:** Code Duplication - Component Pattern
**File:** `dataHomepage/FilterComponents/` (TextFilter.jsx, NumericFilter.jsx, DateFilter.jsx, BooleanFilter.jsx, ListFilter.jsx, VocabularyFilter.jsx, SubjectFilter.jsx)

## Description

All 7 filter components follow the exact same structural boilerplate: same imports, same COMPARATORS composition, same `(props, ref)` signature, identical PropTypes, same `withStyles` wrapping, and same `FilterComponentManager.registerFilterComponent()` call.

Additionally, BooleanFilter and ListFilter are structurally almost identical, differing only in how they build the options list.

## Impact

~70 lines of duplicated boilerplate across 7 files. Adding a new filter type requires copying and modifying an entire file.

## Possible Solutions

1. **Create base filter HOC** -- `createFilter({ name, comparators, render })` that handles registration, styling, PropTypes, and ref forwarding.
2. **Create base filter component** -- A component that accepts a render prop for the filter-specific content.
3. **Merge BooleanFilter and ListFilter** -- Parameterize the options source.

## Estimated Time to Fix

3-4 hours (create base component/HOC, migrate 7 filters, test all filter types in LiveTable).
