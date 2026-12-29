# Bug Investigation: <bug-slug or title>

## Summary & Symptoms
- **Reported issue:** <symptom, error message, or ticket link>
- **Environment / scope:** <environment, service, or affected flow>
- **Reproduction:** <steps or conditions that trigger the bug>

## Confirmed Facts & Evidence
- `path/to/file.ext:line` — <observed behavior in code>
- `bug-analysis/<bug-slug>/logs.txt:line` — <observed error, trace, or payload>

## Hypotheses Tested
- **[Confirmed]** <hypothesis> — <evidence confirming it>
- **[Ruled out]** <hypothesis> — <evidence disproving it>

## Root Cause
<Concise explanation of why the bug occurs, citing exact code paths and state conditions.>

## Proposed Fix Plan
1. `path/to/file.ext` — <minimal change required and why>
2. `path/to/test.ext` — <regression test to add or update>

## Verification Steps
1. <Step or test command to verify the fix resolves the root cause>
2. <Check to confirm no regressions in adjacent flows>
