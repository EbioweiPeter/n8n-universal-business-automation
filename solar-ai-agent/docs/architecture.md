# Solar Business AI Agent — System Architecture

## 1. Overview

The Solar Business AI Agent is an n8n-based workflow prototype designed to assess solar customer enquiries, use connected tools, and require human approval before proceeding with approved processing.

The design combines an AI agent, structured output, decision validation, a human approval step and a separate error-handling workflow.

## 2. Architecture

```mermaid
flowchart TD
    A[Chat Trigger] --> B[AI Agent]
    B --> C[Structured Assessment]
    C --> D[Prepare Human Approval]
    D --> E[Wait for Human Approval]
    E --> F[Capture Human Decision]
    F --> G{Decision Approved?}
    G -->|Yes| H[Handle Approved Request]
    G -->|No| I[Handle Rejected Approval]

    J[Error Trigger] --> K[Format Error Report]
```

The error workflow is separate from the main workflow.

## 3. AI Agent Components

The AI Agent connects to:

- OpenAI Chat Model for language processing.
- Simple Memory for conversational context.
- Calculator for calculations.
- Google Sheets Get Rows for read-only customer record lookup.
- Structured Output Parser for consistent response fields.

## 4. Human Approval

Before the approved processing path, the workflow prepares an approval request with:

- `approval_status`
- `approval_required`
- `approval_action`

The Wait node pauses execution for a human decision.

The decision is captured and validated. Only the exact value `approved` enters the approved branch. Rejected, invalid or missing decisions enter the hold branch.

## 5. Decision Outcomes

### Approved

The workflow records:

- Approval decision.
- Approval timestamp.
- Processing status: `Approved - Awaiting CRM`.
- Manual review flag: `false`.

This does not create a CRM record because the CRM write action is currently disconnected.

### Rejected or invalid

The workflow records:

- Processing status: `On Hold`.
- Hold reason.
- Approval decision, where supplied.
- Manual review flag: `true`.

## 6. Error Handling

The separate error workflow contains:

1. Error Trigger.
2. Format Error Report.

The formatter extracts the error message, failed node, execution ID and timestamp.

The formatter passed a sample-event test. Automatic handling of a real main-workflow failure has not yet been verified.

## 7. Security and Operational Boundaries

- Main workflow is inactive.
- Google Sheets lookup is read-only.
- CRM write actions are disconnected.
- Notification actions are disconnected.
- Webhook approval uses Basic Authentication.
- Credentials and spreadsheet connections must be reconfigured after importing the sanitised workflow.

Never publish passwords, API keys, webhook secrets or private customer data.

## 8. Current Status

This is a tested portfolio prototype. Approval decision branches and sample error formatting have been tested. Live CRM writes, notifications and automatic error delivery remain outstanding.

The architecture documents the implemented workflow and its current limitations; it does not represent a live customer deployment.
