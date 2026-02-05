# D05: Extract Color Factories in themeStyle

**Severity:** Low
**Type:** Code Duplication - Style Factory
**File:** `themeStyle.jsx` (lines 103-194)

## Description

7 identical `*BoxShadow` definitions and 7 identical `*CardHeader` definitions follow the same template with only the color variable changing.

```javascript
const primaryBoxShadow = {
  boxShadow: "0 4px 20px 0 rgba(" + hexToRgb(blackColor) + ",.14), 0 7px 10px -5px rgba(" + hexToRgb(primaryColor[0]) + ",.4)"
};
// ... 6 more identical patterns

const warningCardHeader = {
  background: "linear-gradient(60deg, " + warningColor[1] + ", " + warningColor[2] + ")",
  ...warningBoxShadow
};
// ... 6 more identical patterns
```

## Impact

~70 lines of duplicated code. Any style change must be replicated across 7 definitions.

## Possible Solutions

1. **Create factory functions** -- `const makeBoxShadow = (color) => ({ boxShadow: ... })` and `const makeCardHeader = (color, shadow) => ({ background: ..., ...shadow })`.
2. **Generate from color array** -- Loop over a colors config to generate all definitions.

## Estimated Time to Fix

1 hour (create factories, replace definitions, verify all card headers render correctly).
