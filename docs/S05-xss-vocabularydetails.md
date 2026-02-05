# S05: XSS via dangerouslySetInnerHTML in VocabularyDetails

**Severity:** High
**Type:** Security - Cross-Site Scripting (Stored XSS)
**File:** `VocabularyDetails.jsx` (line 94)

## Description

The vocabulary description field is rendered as raw HTML without sanitization. Vocabulary descriptions come from external vocabulary sources such as BioPortal. If a vocabulary source contains malicious HTML/JavaScript in the description field, it will execute in the browser.

```javascript
<Typography><span dangerouslySetInnerHTML={{ __html: vocabulary.description }} /></Typography>
```

## Impact

Stored XSS -- the malicious payload persists in the vocabulary data and executes for every user who views the vocabulary details. Could lead to session hijacking, credential theft, or data exfiltration.

## Possible Solutions

1. **Sanitize with DOMPurify** -- `dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(vocabulary.description) }}`.
2. **Use a Markdown renderer** -- If descriptions use limited formatting, parse as Markdown instead of raw HTML.
3. **Strip all HTML** -- Use a text-only rendering if rich formatting is not required.

## Estimated Time to Fix

30 minutes (add DOMPurify dependency and wrap the description).
