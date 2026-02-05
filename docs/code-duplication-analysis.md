# Code Duplication Analysis: CARDS Aggregated Frontend

**Date:** 2026-02-05
**Scope:** `aggregated-frontend/src/main/frontend/src/` (~301 files, ~73K LOC)
**Stack:** React 19 + MUI 7 + React Router 7 + Webpack 5

---

## Executive Summary

Analysis of code duplication and redundancy patterns across the codebase. **10 findings** identified, with potential to eliminate ~560+ lines of duplicated code through targeted refactoring.

---

## 1. Duplicated Fetch/API Patterns

### D1: `response.ok ? response.json() : Promise.reject(response)` -- 55+ instances

This exact expression appears in **55+ locations** across 35+ files:

```javascript
.then((response) => response.ok ? response.json() : Promise.reject(response))
```

Heaviest files:

| File | Count |
|------|-------|
| `VariantFilesContainer.jsx` | 5 |
| `questionnaire/Subject.jsx` | 4 |
| `patient-portal/ClinicDashboard.jsx` | 4 |
| `questionnaireEditor/ReferenceInput.jsx` | 4 |
| `questionnaire/Form.jsx` | 3 |
| `Statistics/UserStatistics.jsx` | 3 |
| `patient-portal/QuestionnaireSet.jsx` | 3 |

**Recommendation:** Extract to `fetchJson(url, options)` utility function.

### D2: `useContext(GlobalLoginContext)` Boilerplate -- 40+ components

The two-line pattern appears in over **40 separate components**:

```javascript
import { fetchWithReLogin, GlobalLoginContext } from "../login/ReLoginDialog.js";
// ...
const globalLoginDisplay = useContext(GlobalLoginContext);
```

Variable naming varies: `globalLoginDisplay` in most files, but `globalContext` in `AdminConfigScreen.jsx`, `ResourceQuery.jsx`, and `UserStatistics.jsx`.

**Recommendation:** Create `useFetchWithReLogin()` custom hook encapsulating both context access and the fetch wrapper.

### D3: Mixed `fetch()` vs `fetchWithReLogin()` Usage

Some files use raw `fetch()` while most use `fetchWithReLogin()`:

**Raw `fetch()`:** `VocabularyDirectory.jsx`, `LoginForm.js`, `RegistrationForm.js`, `assetManager.jsx`, `DowntimeBanner.jsx`, `AddressQuestion.jsx`, `Questionnaire.jsx`, `SubjectTypeDialog.jsx`, `patient-portal/index.jsx`, `patient-portal/ToUDialog.jsx`, `patient-portal/PatientIdentification.jsx`, `NewQuestionnaireDialog.jsx`

This inconsistency means some API calls will not trigger re-login dialogs on 401 errors, causing silent failures.

---

## 2. Duplicated Style Definitions

### D4: Box-Shadow Color Blocks in `sidebarStyle.jsx` -- ~150 lines

**File:** `themePage/Sidebar/sidebarStyle.jsx` lines 193-345

**8 nearly identical color blocks** (blue, teal, green, orange, red, rose, bronze, purple) each following this 18-line template:

```javascript
colorName: {
    backgroundColor: colorValue[0],
    boxShadow:
        "0 12px 20px -10px rgba(" +
        hexToRgb(colorValue[0]) +
        ",.28), 0 4px 20px 0 rgba(" +
        hexToRgb(blackColor) +
        ",.12), 0 7px 8px -5px rgba(" +
        hexToRgb(colorValue[0]) +
        ",.2)",
    "&:hover": {
      backgroundColor: colorValue[0],
      boxShadow: /* exact same shadow string repeated */
    }
},
```

**Recommendation:** Replace with factory function:
```javascript
function colorShadow(color) {
  return { backgroundColor: color[0], boxShadow: ..., "&:hover": { ... } };
}
```
Saves ~140 lines.

### D5: Box-Shadow + Card Header Factories in `themeStyle.jsx`

**File:** `themeStyle.jsx` lines 103-194

**7 identical `*BoxShadow` definitions** and **7 identical `*CardHeader` definitions**:

```javascript
const primaryBoxShadow = {
  boxShadow: "0 4px 20px 0 rgba(" + hexToRgb(blackColor) + ",.14), 0 7px 10px -5px rgba(" + hexToRgb(primaryColor[0]) + ",.4)"
};
// ... 6 more identical patterns
```

**Recommendation:** Generate programmatically from a color array. Saves ~70 lines.

### D9: `headerSection`/`footerSection` Near-Duplication

**File:** `questionnaire/QuestionnaireStyle.jsx` lines 407-451

5 out of 7 sub-properties are identical between these two definitions. Only `top`/`bottom` and `paddingTop`/`paddingBottom` differ.

**Recommendation:** Extract shared base style. Saves ~15 lines.

---

## 3. Duplicated Component Logic

### D6: Action Button Variant Renderer -- 4 components

Four action button components share a nearly identical rendering pattern:

1. `dataHomepage/DeleteButton.jsx` (lines 201-216)
2. `dataHomepage/ExportButton.jsx` (lines 519-533)
3. `dataHomepage/PrintButton.jsx` (lines 120-134)
4. `locking/SubjectLockAction.jsx` (lines 334-351)

All use the same template:
```jsx
{ variant == "icon" ?
    <Tooltip title={buttonText}>
      <IconButton component="span" onClick={handler} className={className} size={size}>
        <SomeIcon fontSize={size == "small" ? size : undefined}/>
      </IconButton>
    </Tooltip>
    :
    <Button onClick={handler} size={size}
      startIcon={variant == "extended" ? <SomeIcon /> : undefined}>
      {buttonText}
    </Button>
}
```

All share the same PropTypes definition:
```javascript
variant: PropTypes.oneOf(["icon", "text", "extended"])
```

**Recommendation:** Extract to shared `ActionButton` wrapper component. Saves ~60 lines.

### D7: Filter Component Structural Boilerplate -- 7 components

All 7 filter components in `dataHomepage/FilterComponents/` follow the exact same structure:

1. Import `FilterComparators`, `FilterComponentManager`, `checkPropTypes`, `QuestionnaireStyle`
2. Compose COMPARATORS from `DEFAULT_COMPARATORS.slice().concat(...)`
3. Define component with `(props, ref)` signature
4. Define identical PropTypes
5. Apply `withStyles(Component, QuestionnaireStyle)`
6. Call `FilterComponentManager.registerFilterComponent(...)`

**Files:** `TextFilter.jsx`, `NumericFilter.jsx`, `DateFilter.jsx`, `BooleanFilter.jsx`, `ListFilter.jsx`, `VocabularyFilter.jsx`, `SubjectFilter.jsx`

Additionally, `BooleanFilter.jsx` and `ListFilter.jsx` are structurally almost identical -- same imports, same `COMPARATORS`, both render `<Select>` with `<MenuItem>`, differ only in how they build the options list.

**Recommendation:** Create base filter component or HOC. Saves ~70 lines.

---

## 4. Duplicated Utility Patterns

### D8: `open/close/error` Dialog State Pattern -- 5+ components

Components like `DeleteButton.jsx`, `ExportButton.jsx`, `SubjectLockAction.jsx`, `VocabularyAction.jsx`, and `VocabularyDetails.jsx` all implement identical dialog state management:

```javascript
const [ open, setOpen ] = useState(false);
let openDialog = () => { if (!open) setOpen(true); }
let closeDialog = () => { if (open) setOpen(false); }

const [ errorOpen, setErrorOpen ] = useState(false);
const [ errorMessage, setErrorMessage ] = useState("");
let openError = () => { closeDialog(); setErrorOpen(true); }
let closeError = () => { setErrorOpen(false); }
```

And render:
```jsx
<ErrorDialog open={errorOpen} onClose={closeError}>
    <Typography>{errorMessage}</Typography>
</ErrorDialog>
```

**Recommendation:** Extract to `useDialog()` custom hook. Saves ~50 lines.

### D10: DateTimePicker Configuration Duplication

**Files:** `dataHomepage/ExportButton.jsx` (lines 253-275), `dataHomepage/FilterComponents/DateFilter.jsx` (lines 58-81)

Both contain identical `<LocalizationProvider>` + `<DateTimePicker>` markup with the same `slotProps` configuration.

**Recommendation:** Extract shared DateTimePicker wrapper. Saves ~20 lines.

---

## 5. Other Redundancies

- **`require()` vs `import`:** 5 vocabulary files use `const Phase = require("./phaseCodes.json")` instead of ES module `import`
- **Identical styles:** `checkbox` and `radiobox` in `QuestionnaireStyle.jsx` are identical (`margin: theme.spacing(-2,0)`)
- **Multiple `hidden` style definitions:** `hiddenQuestion`, `hiddenSection`, `hiddenFooter`, `hiddenDiv` across files all define `display: "none"`

---

## Summary: Refactoring Priorities

| Priority | Issue | Files Affected | Est. Lines Saved |
|----------|-------|----------------|-----------------|
| 1 | Extract `fetchJson()` utility | 35+ files, 55+ instances | ~55 |
| 2 | Create `useFetchWithReLogin()` hook | 40+ files | ~80 |
| 3 | Color shadow factory in `sidebarStyle.jsx` | 1 file | ~140 |
| 4 | Color shadow/header factories in `themeStyle.jsx` | 1 file | ~70 |
| 5 | Shared `ActionButton` variant renderer | 4 files | ~60 |
| 6 | Base filter component/HOC | 7 files | ~70 |
| 7 | `useDialog()` custom hook | 5+ files | ~50 |
| 8 | Shared DateTimePicker wrapper | 2 files | ~20 |
| 9 | Merge `headerSection`/`footerSection` base | 1 file | ~15 |
| 10 | Merge `checkbox`/`radiobox` styles | 1 file | ~3 |
| | **Total** | | **~563** |
