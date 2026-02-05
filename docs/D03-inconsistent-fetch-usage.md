# D03: Inconsistent fetch vs fetchWithReLogin Usage

**Severity:** Medium
**Type:** Code Duplication - Inconsistency
**File:** Multiple files including `VocabularyDirectory.jsx`, `AddressQuestion.jsx`, `Questionnaire.jsx`, `patient-portal/index.jsx`

## Description

12+ files use raw `fetch()` while most of the codebase uses `fetchWithReLogin()`. This inconsistency means some API calls will not trigger re-login dialogs on 401 errors, causing silent failures when sessions expire.

Files using raw `fetch()`: VocabularyDirectory.jsx, LoginForm.js, RegistrationForm.js, assetManager.jsx, DowntimeBanner.jsx, AddressQuestion.jsx, Questionnaire.jsx, SubjectTypeDialog.jsx, patient-portal/index.jsx, patient-portal/ToUDialog.jsx, patient-portal/PatientIdentification.jsx, NewQuestionnaireDialog.jsx.

Note: Some of these (LoginForm, RegistrationForm, patient-portal pages) correctly use raw fetch because they operate outside the authenticated session. Others (VocabularyDirectory, AddressQuestion, Questionnaire) should use fetchWithReLogin.

## Impact

Silent failures when user sessions expire. Instead of showing a re-login dialog, these components fail silently, leaving users confused about why actions aren't working.

## Possible Solutions

1. **Audit each usage** -- Determine which raw `fetch()` calls should use `fetchWithReLogin()` and which are intentionally unauthenticated.
2. **Add comments** -- Document intentionally unauthenticated fetch calls.
3. **Use the custom hook from D02** -- After creating the hook, migrate appropriate files.

## Estimated Time to Fix

2-3 hours (audit each fetch call, migrate appropriate ones, test authentication behavior).
