# Bug and Code Quality Analysis: CARDS Aggregated Frontend

**Date:** 2026-02-05
**Scope:** `aggregated-frontend/src/main/frontend/src/` (~301 files, ~73K LOC)
**Stack:** React 19 + MUI 7 + React Router 7 + Webpack 5

---

## Executive Summary

Deep analysis of bugs, React anti-patterns, error handling gaps, race conditions, null/undefined issues, logic errors, and performance problems. **15 findings** identified, including 1 Critical bug that completely breaks patient portal token authentication.

---

## 1. REACT ANTI-PATTERNS / BUGS

### B1 [CRITICAL]: `setAuthToken(authToken)` Typo Breaks Patient Auth

**File:** `patient-portal/PatientIdentification.jsx`
**Lines:** 202-203

```javascript
let auth_token = new URLSearchParams(window.location.search).get("auth_token");
setAuthToken(authToken);  // BUG: should be auth_token, not authToken
```

`authToken` is the state variable (initially `undefined`). This sets the auth token state to `undefined` instead of the value from the URL. The `identify()` function then sends `authToken && requestData.append("auth_token", authToken)` which will never append the token. **Token-based authentication for the patient portal is fundamentally broken by this typo.**

### B2 [HIGH]: Bitwise OR Instead of Logical OR

**File:** `questionnaire/SelectableAreaQuestion.jsx`
**Line:** 396

```javascript
answers={notApplicableChecked ?
    [[notApplicableOption.label | notApplicableOption.value, notApplicableOption.value]] : selection}
```

`label | value` uses bitwise OR (`|`) instead of logical OR (`||`). Since these are strings, bitwise OR coerces to numbers (`NaN | NaN = 0`), so the answer label becomes `0`.

### B3 [HIGH]: `props.history.push` -- Removed API in React Router 7

**File:** `questionnaire/Form.jsx`
**Line:** 777

```javascript
onExit={() => props.history.push("/")}
```

Component uses `useNavigate()` (line 140), but `SessionExpiryWarningModal`'s `onExit` callback references `props.history.push("/")`. In React Router 7, `props.history` does not exist. Crashes at runtime when user clicks "Save and exit" on the session expiry modal.

### B4 [HIGH]: `history` Prop Passed to `<Router>` -- React Router 7 Incompatibility

**File:** `patient-portal/index.jsx`
**Lines:** 105-111

```javascript
const hist = createBrowserHistory();
hist.listen(({ action, location }) => window.dispatchEvent(new Event("beforeunload")));
<Router history={hist}>
```

`BrowserRouter` in React Router 7 does not accept a `history` prop. The `hist.listen` has no effect, breaking autosave-on-navigate behavior for the patient portal.

### B10 [MEDIUM]: Stale Closure in `saveDataWithCheckin` Event Listener

**File:** `questionnaire/Form.jsx`
**Lines:** 184-197

```javascript
useEffect(() => {
    if (isEdit) {
      window.addEventListener("beforeunload", saveDataWithCheckin, true);
      return (() => {
        window.removeEventListener("beforeunload", saveDataWithCheckin, true);
      });
    }
  }, [isEdit]);
```

Dependency array only contains `[isEdit]`, but `saveDataWithCheckin` closes over `formNode`, `globalLoginDisplay`, `baseVersion`, and many other state variables. The event handler holds stale references.

### B11 [MEDIUM]: Direct State Mutation in SelectableAreaQuestion

**File:** `questionnaire/SelectableAreaQuestion.jsx`
**Lines:** 245-246, 253-254

```javascript
mapEntry.isHovered = true;   // Mutating state object directly!
updateAreaColor(mapEntry);
```

`mapEntry` objects are elements within the `map` state array. Mutating them directly bypasses React's state management and may not trigger re-renders.

### B12 [MEDIUM]: Direct State Mutation in Section

**File:** `questionnaire/Section.jsx`
**Lines:** 323-325

```javascript
onAddedAnswerPath={(newAnswers) => {
    newAnswers[ID_STATE_KEY] = newAnswers[ID_STATE_KEY] + 1;
    setRemovableAnswers(newAnswers);
}}
```

The `newAnswers` object is mutated in place before being passed to `setRemovableAnswers`. React may not re-render because the reference hasn't changed.

### B14 [MEDIUM]: Missing `useMemo` Dependency

**File:** `patient-portal/QuestionnaireSet.jsx`
**Lines:** 238-240

```javascript
const screenType = useMemo(() => {
    return crtStep >= 0 && crtStep < questionnaireIds?.length ? "survey" : "screen";
  }, [crtStep]);
```

Dependency array is `[crtStep]`, but computation also reads `questionnaireIds?.length`. If `questionnaireIds` changes while `crtStep` stays the same, the memoized value will be stale.

---

## 2. ERROR HANDLING GAPS

### B5 [HIGH]: No Error Boundaries Anywhere

**All files**

Zero `ErrorBoundary` components in the entire application. A single runtime exception crashes the entire React tree. For a medical data collection app, a patient mid-way through a survey could lose their progress.

### B7 [HIGH]: Missing `.catch()` on Fetch Calls

**File:** `patient-portal/index.jsx` lines 62-68

```javascript
useEffect(() => {
    fetch(CONFIG)
      .then((response) => response.ok ? response.json() : Promise.reject(response))
      .then((json) => { setAccessConfig(json); });
  }, []);
```

No `.catch()`. If endpoint is unavailable, unhandled promise rejection occurs.

Also missing in:
- `patient-portal/ClinicDashboard.jsx` lines 117-121 (visit info fetch)
- `patient-portal/ClinicDashboard.jsx` lines 133-142 (clinic mapping fetch)
- `login/LoginForm.js` lines 51-55 (SAML domains fetch)

### B8 [HIGH]: Null Dereference Crash on `dob.isValid`

**File:** `patient-portal/PatientIdentification.jsx`
**Line:** 169

```javascript
if (!dob.isValid || !mrn && !hc) {
```

`dob` initial state is `null` (line 111). Before the user enters a date, `!dob.isValid` becomes `!null.isValid`, which throws a `TypeError`.

---

## 3. RACE CONDITIONS

### B6 [HIGH]: No AbortController Usage Anywhere

**All files**

Zero `AbortController` usage across the entire codebase. All fetch calls lack request cancellation. Particularly dangerous in:
- `SubjectSelector.jsx` lines 1044-1113 (pagination changes)
- `ClinicDashboard.jsx` (multiple chained fetches)
- `LiveTable.jsx` (despite `requestNumber` check)

### B9 [MEDIUM]: Event Listener Mismatch (Memory Leak)

**File:** `dataHomepage/LiveTable.jsx`
**Lines:** 188-195

```javascript
useEffect(() => {
    window.addEventListener("LivetableRefresh",  refresh);
    return () => {
      document.removeEventListener("LivetableRefresh",  refresh);
    };
  }, [entryType]);
```

Listener added on `window` but removed from `document`. Different event targets. Cleanup never removes the listener, causing a memory leak on every mount/unmount cycle.

### B13 [MEDIUM]: `setInterval` Not Cleared on Unmount

**File:** `login/LoginForm.js`
**Lines:** 126-131

```javascript
let checkLoginTimer = setInterval(() => {
    if (loginPopup.closed === true) {
        clearInterval(checkLoginTimer);
        handleLogin?.(true);
    }
}, 1000);
```

Created inside a callback with no cleanup if the component unmounts before the popup closes. Interval continues running indefinitely.

---

## 4. PERFORMANCE ISSUES

### B15 [MEDIUM]: Mega-Components

**Files:**
- `questionnaire/Form.jsx` -- 780+ lines, 25+ `useState` calls, 12+ `useEffect` calls
- `patient-portal/QuestionnaireSet.jsx` -- 935 lines, 30+ state variables, 18+ `useEffect` calls

Both handle fetching, saving, pagination, subject changes, session expiry, error dialogs, and UI rendering in one function. Any state change triggers full re-evaluation.

---

## Summary Table

| # | Issue | File | Severity | Category |
|---|-------|------|----------|----------|
| B1 | `setAuthToken(authToken)` typo breaks patient auth | PatientIdentification.jsx:203 | CRITICAL | Bug |
| B2 | Bitwise OR `\|` instead of logical OR `\|\|` | SelectableAreaQuestion.jsx:396 | HIGH | Logic error |
| B3 | `props.history.push` -- dead code in React Router 7 | Form.jsx:777 | HIGH | React anti-pattern |
| B4 | `<Router history={hist}>` -- RR7 incompatibility | patient-portal/index.jsx:111 | HIGH | React anti-pattern |
| B5 | No Error Boundaries in entire application | All files | HIGH | Error handling |
| B6 | No AbortController usage in entire application | All files | HIGH | Race condition |
| B7 | Missing `.catch()` on multiple fetch chains | index.jsx, ClinicDashboard.jsx | HIGH | Error handling |
| B8 | Null dereference crash on `dob.isValid` | PatientIdentification.jsx:169 | HIGH | Null/undefined |
| B9 | Event listener mismatch: window vs document | LiveTable.jsx:190-193 | MEDIUM | Memory leak |
| B10 | Stale closure on beforeunload handler | Form.jsx:184-197 | MEDIUM | React anti-pattern |
| B11 | Direct state mutation (map entries) | SelectableAreaQuestion.jsx:245 | MEDIUM | React anti-pattern |
| B12 | Direct state mutation (removableAnswers) | Section.jsx:323-325 | MEDIUM | React anti-pattern |
| B13 | setInterval leak in LoginForm | LoginForm.js:126-131 | MEDIUM | Memory leak |
| B14 | Missing useMemo dependency (questionnaireIds) | QuestionnaireSet.jsx:238-240 | MEDIUM | React anti-pattern |
| B15 | Mega-components (Form, QuestionnaireSet) | Form.jsx, QuestionnaireSet.jsx | MEDIUM | Performance |

---

## Recommendations

1. **Fix `setAuthToken` typo** (B1) -- 1-line fix, restores patient portal authentication.
2. **Fix bitwise OR** (B2) -- 1-character fix.
3. **Fix React Router 7 incompatibilities** (B3, B4) -- replace `props.history.push` with `navigate()`, remove `history` prop from `<Router>`.
4. **Add Error Boundaries** (B5) -- wrap major route sections.
5. **Fix event listener mismatch** (B9) -- change `document` to `window` in cleanup.
6. **Add `.catch()` handlers** (B7) -- to all fetch chains lacking them.
7. **Add `AbortController`** (B6) -- to fetch calls in components with changing dependencies.
8. **Fix null dereference** (B8) -- add null check before accessing `dob.isValid`.
