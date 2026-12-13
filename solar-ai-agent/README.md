# Solar Business AI Agent

An n8n AI-agent workflow prototype for assessing solar customer enquiries, structuring information and routing requests through human approval before any customer-record action.

**Project status:** Tested portfolio prototype; not deployed for live customer operations  
**Platform:** n8n 2.45.7  
**AI integration:** OpenAI Chat Model

## The business problem

Solar installers receive enquiries with different system requirements, budgets, locations and levels of technical detail. Teams need to understand each request, identify missing information, check existing customer records and decide which enquiries need attention.

This project demonstrates how an AI agent can assist with that assessment while leaving consequential approval decisions to a human reviewer.

## What the agent does

The AI Agent connects to:

- OpenAI Chat Model for language understanding and response generation.
- Simple Memory for conversational context.
- Calculator for supported calculations.
- Google Sheets for read-only customer record lookup.
- Structured Output Parser for predictable output.

The surrounding n8n workflow applies conditional routing and approval controls.

## Workflow

1. Receive a customer enquiry through the n8n chat trigger.
2. Assess the request using the AI Agent and connected tools.
3. Return structured information.
4. Evaluate the result through conditional routing.
5. Prepare an approval request with a pending status.
6. Pause through an authenticated POST webhook for a human decision.
7. Validate the submitted decision.
8. Route only an exact `approved` decision to the approved branch.
9. Send rejected, invalid or missing decisions to the hold/manual-review branch.

## Approval testing

| Decision submitted | Expected result | Tested outcome |
|---|---|---|
| `approved` | Approved branch | Approved status and timestamp recorded |
| `rejected` | Hold branch | On Hold; manual review required |
| `maybe` | Hold branch | On Hold; manual review required |
| Missing decision | Hold branch | On Hold; manual review required |

The approved branch records the approval decision and timestamp. The hold branch records the received decision and flags the request for manual review.

## Error handling

A separate workflow, `Day 14 – Solar AI Agent Error Handler`, uses an Error Trigger followed by a Format Error Report node.

The formatter extracts:

- Error message.
- Last executed node.
- Execution ID.
- Error timestamp.

**Real error-handling test: PASSED.**

A separate workflow named `TEST – Solar Error Handler` was configured to use Day 14 as its error workflow.

A controlled failure was generated using a Code node. Day 14 received the actual webhook error event from the separate test workflow and successfully formatted its details.

The test confirmed the source workflow, failed node, actual error message, execution ID and timestamp.

This verifies real error delivery from the separate test workflow. Error delivery from a failure inside the main Day 13 workflow has not yet been independently tested.

## Safety and deployment status

The main Day 13 workflow remains inactive.

- Google Sheets lookup is read-only.
- Customer-record creation remains disconnected.
- Notification actions remain disconnected.
- Human approval is required before the approved branch proceeds.
  
**Workflow export:** [Day 13 Solar AI Agent portfolio JSON](Day13_Solar_AI_Agent_PORTFOLIO.json)

**Portfolio presentation:** [Solar Business AI Agent (PDF)](Solar%20Business%20AI%20Agent.pdf)

The export requires your own credentials and Google Sheets resource configuration after import.

This is a tested portfolio prototype, not a live production deployment.

Before production use, it needs HTTPS, reviewer access controls, secure credential management, audit logging, appropriate rate and replay protection, and end-to-end integration testing.

### Day 14 – Error Handling and Monitoring

The error-handler workflow was tested using a separate controlled test workflow that generated an error event.

The Error Trigger received the test event, and the Format Error Report node successfully extracted and formatted:

- `workflow_error`: Error message
- `failed_node`: Name of the node that failed
- `execution_id`: Execution identifier
- `error_recorded_at`: ISO-formatted timestamp

The test also confirmed that the original execution data was preserved.

**Test result:** Successful. All four error-report fields were populated with the expected values.

**Safety controls:**
- The error-handler workflow remains inactive.
- No email or Telegram notifications are connected.
- No external write actions are configured.

**Limitation:** Error delivery from an actual Day 13 Solar Business AI Agent failure has not yet been verified. The successful test used a separate controlled workflow.

## Technology

| Component | Purpose |
|---|---|
| n8n | Workflow orchestration |
| OpenAI Chat Model | AI model |
| AI Agent | Tool-using enquiry assessment |
| Simple Memory | Conversational context |
| Calculator | Supported calculations |
| Google Sheets | Read-only customer lookup |
| Structured Output Parser | Consistent output |
| Webhook + Basic Auth | Human decision submission |
| Error Trigger | Separate error handling |
| JSON | Workflow export |

## Reproducing the prototype

1. Install a compatible n8n version. Development used n8n 2.45.7.
2. Import the sanitised workflow JSON.
3. Reconnect your own OpenAI and Google Sheets credentials.
4. Configure your own spreadsheet and verify the lookup remains read-only.
5. Configure a new Basic Auth credential for the approval webhook.
6. Import and configure the separate error-handler workflow.
7. Test with synthetic customer records.
8. Keep the main workflow inactive and write/notification actions disconnected until reviewed and authorised.

Never publish webhook resume URLs, passwords, Authorization headers, API keys or real customer information.

## Test evidence and limitations

**Verified:**

- Approved, rejected, invalid and missing approval decisions.
- Approved branch status and timestamp.
- Hold branch and manual-review flag.
- Real controlled error delivery to Day 14.
- Error message, failed node, execution ID and timestamp extraction.

**Not yet demonstrated:**

- Live customer enquiries in a deployed solar business.
- Actual CRM record creation.
- Live email or WhatsApp delivery.
- Automatic error handling from a real failure inside the main Day 13 workflow.
- Production security review, load testing or measured business outcomes.

Screenshots:

- `screenshots/day13-approved-execution.png`
- `screenshots/day14-real-error-handler-test.png`

## What this project demonstrates

This project combines a tool-using AI Agent, structured output, external data lookup, conditional routing, authenticated human approval, safe rejection handling and a separate error workflow.

The central design decision is that the AI can assist with assessment, but cannot approve its own consequential business action.

## Author

**Ebiowei Peter**  
n8n Automation | AI Agent Workflows | CRM and Business Process Automation

[Main GitHub repository](https://github.com/EbioweiPeter/n8n-universal-business-automation)
