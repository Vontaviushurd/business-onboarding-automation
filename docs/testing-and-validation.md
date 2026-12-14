# Testing and Validation

This document is a validation plan. It does not represent completed production testing.

## Pre-test safeguards

- Use a designated test deal in HubSpot.
- Use non-sensitive sample contact and company information.
- Confirm the connected Google Drive destination is appropriate for test data.
- Confirm the scenario's schedule and activation state before testing.
- Do not use real client information in screenshots or repository examples.

## Functional test cases

| Test | Expected result | Status |
|---|---|---|
| A deal reaches Closed Won | Make detects the qualifying deal | Not documented |
| Associated contact lookup | Correct associated contact is retrieved | Not documented |
| Associated company lookup | Correct associated company is retrieved | Not documented |
| Parent folder creation | A folder is created using the deal name | Not documented |
| Subfolder creation | All seven expected folders are created under the parent | Not documented |
| Scenario completion | Execution ends after the seventh subfolder action | Not documented |
| Parent folder naming | Team member can rename it to the client/company name | Manual process |

## Reliability tests to add

1. Observe what happens if the associated contact is missing.
2. Observe what happens if the associated company is missing.
3. Test a Google Drive permission or folder-creation failure.
4. Determine whether a repeated trigger can create duplicate parent folders.
5. Determine whether a partial failure can be safely resumed without creating duplicate subfolders.

## Evidence to record

For each test, record:
- Date and environment used.
- Sanitized test deal identifier.
- Make execution result.
- Whether the expected Drive folder structure was created.
- Any errors, retries, or manual recovery steps.

## Current validation status

The scenario's modules and schedule have been configured, but a successful end-to-end production test has not yet been documented. Duplicate-run prevention and error recovery also remain unverified.

Do not describe the workflow as fully tested or production-proven until the test cases above have been executed and the results recorded.
