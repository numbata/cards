# B15: Mega-Components Need Decomposition

**Severity:** Medium
**Type:** Code Quality - Performance
**File:** `questionnaire/Form.jsx`, `patient-portal/QuestionnaireSet.jsx`

## Description

Two components are excessively large and handle too many concerns:

- **Form.jsx:** 780+ lines, 25+ `useState` calls, 12+ `useEffect` calls. Handles fetching, saving, pagination, subject changes, session expiry, error dialogs, and UI rendering all in one function.
- **QuestionnaireSet.jsx:** 935 lines, 30+ state variables, 18+ `useEffect` calls. Manages the entire patient survey flow including navigation, save logic, step management, and UI.

Any state change in these components triggers a re-evaluation of the entire component body, including recreating all closure-based event handlers.

## Impact

Poor performance due to unnecessary re-renders. Difficult to maintain, test, and debug due to complex interdependencies between state variables and effects. High risk of introducing bugs when making changes.

## Possible Solutions

1. **Extract custom hooks** -- Move related state + effects into custom hooks (e.g., `useFormSave`, `useFormPagination`, `useSurveyNavigation`).
2. **Split into sub-components** -- Extract logical sections into smaller components that only re-render when their specific props change.
3. **Use React.memo** -- Memoize child components to prevent cascading re-renders.
4. **Use useReducer** -- Consolidate related state variables into a single reducer for more predictable state management.

## Estimated Time to Fix

8-16 hours per component (significant refactoring that requires careful testing of all form submission and navigation flows).
