# D06: Extract Shared ActionButton Variant Renderer

**Severity:** Low
**Type:** Code Duplication - Component Extraction
**File:** `dataHomepage/DeleteButton.jsx`, `dataHomepage/ExportButton.jsx`, `dataHomepage/PrintButton.jsx`, `locking/SubjectLockAction.jsx`

## Description

Four action button components share an identical rendering pattern for icon/text/extended variants, including the same PropTypes definition.

```jsx
{ variant == "icon" ?
    <Tooltip title={buttonText}>
      <IconButton component="span" onClick={handler} size={size}>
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

## Impact

~60 lines of duplicated rendering logic. Bug fixes or style changes to button rendering must be applied in 4 places.

## Possible Solutions

1. **Create shared `ActionButton` component** -- Accept `icon`, `text`, `variant`, `onClick`, `size` props and render accordingly.
2. **Create a higher-order component** -- `withActionButton(WrappedComponent, { icon: SomeIcon, text: "Label" })`.

## Estimated Time to Fix

2 hours (create shared component, update 4 consumers, test all action button variants).
