# B05: No Error Boundaries in Entire Application

**Severity:** High
**Type:** Bug - Missing Error Handling
**File:** All component files

## Description

There are zero `ErrorBoundary` components in the entire application. A single runtime exception in any component (e.g., accessing a property of `undefined`) will crash the entire React tree. For a medical data collection app, this is critical -- a patient mid-way through a survey could lose their progress.

## Impact

Any uncaught JavaScript error in any component crashes the entire application. Users see a blank white screen with no way to recover. In a medical context, this could mean lost patient data and interrupted clinical workflows.

## Possible Solutions

1. **Add route-level error boundaries** -- Wrap each major route section (questionnaire, patient portal, admin) in an ErrorBoundary that shows a friendly error message and recovery options.
2. **Add form-level error boundaries** -- Specifically wrap the Form and QuestionnaireSet components to protect patient data entry.
3. **Use React Router 7 errorElement** -- Configure error elements on route definitions for automatic error handling.
4. **Add error reporting** -- Log errors to a monitoring service for debugging.

## Estimated Time to Fix

3-4 hours (create ErrorBoundary component, wrap major route sections, add fallback UI, test error recovery).
