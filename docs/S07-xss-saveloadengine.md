# S07: XSS via innerHTML in saveLoadEngine

**Severity:** High
**Type:** Security - Cross-Site Scripting
**File:** `pedigree/saveLoadEngine.js` (line 32)

## Description

The `unescapeRestData` function uses `innerHTML` assignment to unescape data. While the resulting node's `innerText` is extracted (not the HTML), the actual HTML parsing still occurs during the assignment. If `data` contains script-triggering markup (e.g., `<img onerror=...>`), the browser will execute it during the parsing step, before `innerText` is read.

```javascript
var tempNode = document.createElement('div');
tempNode.innerHTML = data.replace(/&amp;/, '&');
```

## Impact

Script execution during HTML parsing. Any data from the server containing malicious markup triggers XSS.

## Possible Solutions

1. **Use DOMParser** -- `new DOMParser().parseFromString(data, 'text/html').body.textContent` safely extracts text.
2. **Use textarea trick** -- Create a `<textarea>` element and set its innerHTML (textareas don't execute scripts).
3. **Use a dedicated HTML entity decoder** -- Libraries like `he` decode HTML entities without DOM parsing.

## Estimated Time to Fix

30 minutes (replace innerHTML with DOMParser or textarea approach).
