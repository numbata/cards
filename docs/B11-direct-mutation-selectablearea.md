# B11: Direct State Mutation in SelectableAreaQuestion

**Severity:** Medium
**Type:** Bug - React Anti-Pattern
**File:** `questionnaire/SelectableAreaQuestion.jsx` (lines 245-246, 253-254)

## Description

`mapEntry` objects are elements within the `map` state array. Properties like `isHovered` and `fill` are mutated directly on these state objects, bypassing React's state management. The `updateAreaColor` function also mutates `area.fill` directly. These mutations may not trigger re-renders in all cases.

```javascript
let onMouseEnter = (mapEntry, index) => {
    mapEntry.isHovered = true;   // Direct mutation!
    updateAreaColor(mapEntry);
};
let onMouseLeave = (mapEntry) => {
    mapEntry.isHovered = false;  // Direct mutation!
    updateAreaColor(mapEntry);
};
```

## Impact

Hover effects may not render consistently. React may batch or skip re-renders when it detects the same object reference, leading to visual glitches in the selectable area interface.

## Possible Solutions

1. **Create new objects** -- Clone the map entry before modifying: `const updated = { ...mapEntry, isHovered: true }`.
2. **Use immutable state updates** -- Update the map array with a new array containing the modified entry.
3. **Use useReducer** -- Replace useState with useReducer for more predictable state transitions.

## Estimated Time to Fix

1-2 hours (refactor to immutable state updates and test hover/selection behavior).
