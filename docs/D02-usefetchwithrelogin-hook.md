# D02: Create useFetchWithReLogin Custom Hook

**Severity:** Low
**Type:** Code Duplication - Hook Extraction
**File:** Primarily `login/ReLoginDialog.js` (hook target), affects 40+ files

## Description

The two-line pattern of importing and calling `useContext(GlobalLoginContext)` appears in over 40 separate components, always with the same pair:

```javascript
import { fetchWithReLogin, GlobalLoginContext } from "../login/ReLoginDialog.js";
const globalLoginDisplay = useContext(GlobalLoginContext);
```

Variable naming even varies: `globalLoginDisplay` in most files, but `globalContext` in AdminConfigScreen.jsx, ResourceQuery.jsx, and UserStatistics.jsx.

## Impact

Boilerplate code in 40+ files. Inconsistent variable naming creates confusion. Any change to the authentication pattern requires updating every file.

## Possible Solutions

1. **Create `useFetchWithReLogin()` hook** -- Encapsulate context access and return a bound fetch function: `const fetchWithAuth = useFetchWithReLogin()`.
2. **Combine with fetchJson** -- Create a hook that returns `fetchJsonWithReLogin(url, opts)` combining D01 and D02.

## Estimated Time to Fix

3-4 hours (create hook, update 40+ import sites, test authentication flows).
