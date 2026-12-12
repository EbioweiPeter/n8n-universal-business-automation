# Solar Business AI Agent — Test Report

## 1. Test Overview

**Project:** Solar Business AI Agent  
**Platform:** n8n 2.45.7  
**AI Model:** OpenAI Chat Model  
**Test Type:** Functional, approval and error-handling validation  
**Status:** Tested portfolio prototype; main workflow inactive

## 2. Test Results

| Test | Expected result | Result |
|---|---|---|
| Approved decision | Request moves to approved branch | PASS |
| Rejected decision | Request moves to hold branch | PASS |
| Invalid decision (`maybe`) | Request is not approved | PASS |
| Missing decision | Request is not approved | PASS |
| Approval timestamp | Timestamp recorded on approved path | PASS |
| Error report formatting | Actual error details extracted | PASS |
| Controlled error delivery | Real test failure reaches Day 14 | PASS |
| Main Day 13 error delivery | Real failure from main workflow reaches Day 14 | NOT VERIFIED |
| CRM record creation | New customer record saved | NOT TESTED |
| Notifications | Alert delivered to recipient | NOT TESTED |

## 3. Approval Test Details

Four decision scenarios were tested:

- `approved`: routed to the approved branch.
- `rejected`: routed to the hold branch.
- `maybe`: treated as not approved.
- Missing decision: treated as not approved.

The approved branch records the approval decision and timestamp. The hold branch records the decision and a hold reason.

## 4. Error Handling Test

The separate Day 14 error workflow contains:

1. Error Trigger.
2. Format Error Report.

A separate workflow named `TEST – Solar Error Handler` was configured to use Day 14 as its error workflow.

A controlled failure was generated using a Code node with a deliberate test error.

The actual error event was received by Day 14. The event identified:

- Source workflow: `TEST – Solar Error Handler`
- Failed node: `Code in JavaScript`
- Error message: `TEST: Solar AI Agent error-handler verification`
- Execution mode: `webhook`

The Format Error Report node successfully extracted:

- `workflow_error`
- `failed_node`
- `execution_id`
- `error_recorded_at`

**Result: PASS.** Real error delivery and report formatting were verified using the separate test workflow.

The main Day 13 workflow has not yet undergone its own controlled failure test. Its automatic error delivery therefore remains unverified.

## 5. Safety and Operational Boundaries

- The main Day 13 workflow remains inactive.
- Google Sheets access is read-only.
- Customer record creation is not connected.
- Notification actions are not connected.
- Human approval is required before the approved processing path.
- Credentials and external service connections must be configured after importing the sanitised workflow.
- The separate error-handler test workflow was used only for controlled testing.

## 6. Outstanding Tests

Before considering deployment, complete these checks:

- Trigger a controlled failure in the main Day 13 workflow and verify Day 14 receives it.
- Reconnect Google Sheets and confirm the correct spreadsheet is selected.
- Test CRM writes separately in a controlled environment, after explicit approval.
- Test notifications using a designated test recipient.
- Review webhook authentication and access controls.
- Run end-to-end tests before activating the main workflow.

## 7. Evidence

- `screenshots/day13-approved-execution.png`
- `screenshots/day14-real-error-handler-test.png`

## 8. Conclusion

The approval branches, decision validation and approval timestamp passed the recorded functional tests.

The separate Day 14 error workflow also successfully received and formatted a real, deliberately generated failure event from the test workflow.

Main-workflow error delivery, CRM writes and notifications remain unverified or disconnected. This is a tested portfolio prototype, not a live client deployment or production-certified system.
