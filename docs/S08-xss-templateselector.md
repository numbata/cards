# S08: XSS via innerHTML in templateSelector

**Severity:** High
**Type:** Security - Cross-Site Scripting
**File:** `pedigree/view/templateSelector.js` (lines 48, 58)

## Description

Template images and descriptions are assigned directly to `innerHTML`. On line 58, the `description` is concatenated directly into an HTML string and set via `innerHTML` -- a classic DOM XSS pattern.

```javascript
pictureBox.innerHTML = template.image;
pictureBox.innerHTML = '<table ...>' + pictureBox.description + '</table>';
```

## Impact

If template data can be modified or sourced externally, attackers can inject arbitrary HTML and JavaScript. The string concatenation on line 58 is particularly dangerous as it allows breaking out of the table structure.

## Possible Solutions

1. **Use DOM API** -- Build the table using `document.createElement()` and `textContent` instead of HTML string concatenation.
2. **Sanitize with DOMPurify** -- Sanitize both template.image and description before innerHTML assignment.
3. **Use textContent for descriptions** -- If descriptions don't need HTML formatting, use `textContent` instead.

## Estimated Time to Fix

1 hour (refactor to use DOM API or add sanitization).
