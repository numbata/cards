# D08: Extract useDialog Custom Hook

**Severity:** Low
**Type:** Code Duplication - Hook Extraction
**File:** `dataHomepage/DeleteButton.jsx`, `dataHomepage/ExportButton.jsx`, `locking/SubjectLockAction.jsx`, `VocabularyAction.jsx`, `VocabularyDetails.jsx`

## Description

5+ components implement identical open/close/error dialog state management:

```javascript
const [ open, setOpen ] = useState(false);
let openDialog = () => { if (!open) setOpen(true); }
let closeDialog = () => { if (open) setOpen(false); }

const [ errorOpen, setErrorOpen ] = useState(false);
const [ errorMessage, setErrorMessage ] = useState("");
let openError = () => { closeDialog(); setErrorOpen(true); }
let closeError = () => { setErrorOpen(false); }
```

## Impact

~50 lines of duplicated state management. Any improvement to dialog handling (animations, accessibility) must be replicated in 5+ places.

## Possible Solutions

1. **Create `useDialog()` hook** -- Returns `{ open, openDialog, closeDialog }` for basic dialogs.
2. **Create `useDialogWithError()` hook** -- Extends useDialog with error state management: `{ open, openDialog, closeDialog, errorOpen, errorMessage, openError, closeError }`.

## Estimated Time to Fix

1-2 hours (create hook, update 5+ components, test dialog open/close/error flows).
