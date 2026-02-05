# S03: RCE via new Function() in ComputedQuestion

**Severity:** Critical
**Type:** Security - Remote Code Execution
**File:** `questionnaire/ComputedQuestion.jsx` (line 250)

## Description

The `ComputedQuestion` component takes an `expression` string from the questionnaire definition and evaluates it using `new Function()`. The expression is parsed to extract variable references (`@{...}`) and then executed with form values as arguments. Anyone who can modify questionnaire definitions (including through potential IDOR or privilege escalation) can inject arbitrary JavaScript that executes in every patient's browser when they view the form.

```javascript
result = new Function(expressionArguments, parsedExpression)(...expressionValues);
```

## Impact

In a medical application, this could be used to exfiltrate Protected Health Information (PHI). A compromised or malicious admin could inject JavaScript that sends patient data to an external server whenever a patient fills out a questionnaire.

## Possible Solutions

1. **Replace with a safe expression evaluator** -- Use `mathjs`, `expr-eval`, or `jsep` to parse and evaluate mathematical/logical expressions without arbitrary code execution.
2. **Implement an expression DSL** -- Define a limited set of allowed operations and build a custom parser.
3. **Sandbox evaluation** -- Run expressions in an iframe sandbox or Web Worker with no DOM access.

## Estimated Time to Fix

4-6 hours (need to replace `new Function()` with a safe evaluator, ensure all existing questionnaire expressions still work, and test edge cases).
