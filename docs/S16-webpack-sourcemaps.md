# S16: Source Maps Enabled in Webpack Configuration

**Severity:** Medium
**Type:** Security - Information Disclosure
**File:** `webpack.config.js` (line 54)

## Description

The Webpack configuration defaults to development mode with eval-based source maps. If this configuration is used for production builds, source maps would expose the complete source code to anyone with browser developer tools. The `eval-cheap-module-source-map` setting uses `eval()` to wrap modules, which is incompatible with strict Content Security Policies.

```javascript
mode: 'development',
devtool: 'eval-cheap-module-source-map',
```

## Impact

Full source code exposure in production, aiding attackers in finding additional vulnerabilities. The eval-based devtool also prevents implementation of CSP headers.

## Possible Solutions

1. **Use production mode for builds** -- Ensure production builds set `mode: 'production'` and `devtool: false`.
2. **Use non-eval source maps** -- Switch to `source-map` or `hidden-source-map` for debugging without eval.
3. **Conditional configuration** -- Use environment variables to toggle source maps.

## Estimated Time to Fix

30 minutes (update webpack config to properly handle production vs development modes).
