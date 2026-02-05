# S14: No Client-Side File Upload Validation

**Severity:** Medium
**Type:** Security - Unrestricted File Upload
**File:** `questionnaire/FileQuestion.jsx`, `components/DragAndDrop.jsx`

## Description

The `FileQuestion` component and its underlying `DragAndDrop` component do not enforce file size limits, file type restrictions on the drag-and-drop path, or content validation. The `accept` prop on `<input>` is advisory only (users can bypass it) and the drag-and-drop path does not enforce it at all.

```javascript
// DragAndDrop.jsx line 96
if (e.dataTransfer.files?.length > 0) {
    handleDrop(e.dataTransfer.files);  // No validation
```

## Impact

In a medical application, unrestricted file uploads could be used to store malicious files or perform denial-of-service attacks through oversized uploads.

## Possible Solutions

1. **Add file size validation** -- Check `file.size` against a configurable maximum before uploading.
2. **Enforce file type on drop** -- Check `file.type` and file extension in the drop handler, not just the input element.
3. **Add magic byte validation** -- Read the first few bytes of the file to verify it matches the expected type.
4. **Show user feedback** -- Display clear error messages when files are rejected.

## Estimated Time to Fix

2-3 hours (add validation logic to DragAndDrop and FileQuestion, add error messaging).
