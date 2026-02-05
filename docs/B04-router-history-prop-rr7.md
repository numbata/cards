# B04: Router history Prop Incompatible with React Router 7

**Severity:** High
**Type:** Bug - API Incompatibility
**File:** `patient-portal/index.jsx` (lines 105-111)

## Description

`BrowserRouter` in React Router 7 does not accept a `history` prop. This is a React Router v5 API. The custom history object and its `listen` callback have no effect, meaning navigation changes will not trigger the `beforeunload` event for the patient portal, breaking the autosave-on-navigate behavior.

```javascript
const hist = createBrowserHistory();
hist.listen(({ action, location }) => window.dispatchEvent(new Event("beforeunload")));
<Router history={hist}>
```

## Impact

Autosave-on-navigate is broken in the patient portal. When patients navigate between pages, their form data may not be saved automatically, leading to potential data loss.

## Possible Solutions

1. **Use React Router 7 navigation events** -- Use `useNavigate` and `useBlocker` hooks to detect navigation and trigger saves.
2. **Use `useBeforeUnload` hook** -- React Router 7 provides this hook for beforeunload behavior.
3. **Remove custom history** -- Use plain `<BrowserRouter>` without the history prop and implement save logic via React Router 7 APIs.

## Estimated Time to Fix

2-3 hours (requires understanding the autosave flow and migrating to React Router 7 navigation APIs).
