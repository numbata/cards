# D04: Extract Color Shadow Factory in sidebarStyle

**Severity:** Low
**Type:** Code Duplication - Style Factory
**File:** `themePage/Sidebar/sidebarStyle.jsx` (lines 193-345)

## Description

8 nearly identical 18-line color blocks (blue, teal, green, orange, red, rose, bronze, purple) each follow the same template with only the color value changing. This is approximately 150 lines of pure copy-paste code.

```javascript
blue: {
    backgroundColor: infoColor[0],
    boxShadow:
        "0 12px 20px -10px rgba(" + hexToRgb(infoColor[0]) +
        ",.28), 0 4px 20px 0 rgba(" + hexToRgb(blackColor) +
        ",.12), 0 7px 8px -5px rgba(" + hexToRgb(infoColor[0]) + ",.2)",
    "&:hover": {
      backgroundColor: infoColor[0],
      boxShadow: /* exact same shadow repeated */
    }
},
// ... 7 more identical blocks
```

## Impact

Maintenance burden: any shadow style change must be replicated across 8 blocks. Risk of inconsistency if one block is updated but others are missed.

## Possible Solutions

1. **Create factory function** -- `const colorStyle = (color) => ({ backgroundColor: color[0], boxShadow: ..., "&:hover": { ... } })`.
2. **Use a color map** -- `Object.fromEntries(colorEntries.map(([name, color]) => [name, colorStyle(color)]))`.

## Estimated Time to Fix

1 hour (create factory, replace 8 blocks, verify sidebar appearance).
