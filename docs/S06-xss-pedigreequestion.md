# S06: XSS via dangerouslySetInnerHTML in PedigreeQuestion

**Severity:** High
**Type:** Security - Cross-Site Scripting
**File:** `questionnaire/PedigreeQuestion.jsx` (line 86)

## Description

Pedigree SVG image is injected into the DOM as raw HTML via `dangerouslySetInnerHTML`. The `displayedImage` value originates from pedigree data stored in the existing answer. SVG content can contain embedded `<script>` tags, `onload` event handlers, and other executable content.

```javascript
var image_div = <div className={classes.thumbnail} dangerouslySetInnerHTML={{ __html: displayedImage }}/>;
```

## Impact

If a malicious SVG payload is stored as a pedigree answer (through API manipulation or by a malicious user), it executes when any user views the pedigree. This is a stored XSS vector.

## Possible Solutions

1. **Sanitize SVG with DOMPurify** -- Use DOMPurify with SVG-specific configuration: `DOMPurify.sanitize(displayedImage, { USE_PROFILES: { svg: true } })`.
2. **Render SVG as an image** -- Convert SVG to a data URI and render via `<img>` tag, which blocks script execution.
3. **Use a safe SVG renderer** -- Parse the SVG and re-render only allowed elements.

## Estimated Time to Fix

1 hour (add DOMPurify sanitization and test pedigree rendering).
