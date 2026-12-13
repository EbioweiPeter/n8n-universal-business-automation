# Solar Business AI Agent — Case Study

## Project Summary

The Solar Business AI Agent is an n8n portfolio project designed to demonstrate how an AI-assisted workflow can assess solar customer enquiries, use connected tools and request human approval before proceeding.

**Project type:** Independent portfolio prototype  
**Platform:** n8n 2.45.7  
**AI model:** OpenAI Chat Model  
**Deployment status:** Tested prototype; not a live client deployment

## The Problem

Solar businesses receive enquiries with different system requirements, budgets, locations and installation timelines.

Handling these enquiries manually can involve repetitive information gathering, calculations, customer lookups and decisions about which requests need human attention.

This project explores how an AI-assisted workflow can organise that process while keeping important decisions under human control.

## The Solution

I built an n8n workflow with an AI Agent connected to:

- OpenAI Chat Model for language processing.
- Simple Memory for conversational context.
- Calculator for calculations.
- Google Sheets Get Rows for read-only customer lookup.
- Structured Output Parser for consistent response fields.

The workflow prepares an approval request and pauses for a human decision before entering the approved or hold branch.

## Human Approval

The approval gate is a central part of the design.

The workflow accepts an exact `approved` decision for the approved branch. Rejected, invalid and missing decisions are routed to the hold branch.

The approved branch records the decision, timestamp and processing status. The hold branch records the hold reason and requires manual review.

CRM record creation is not connected. Approval therefore does not automatically create a customer record.


## Error Handling

A separate n8n workflow, `Day 14 – Solar AI Agent Error Handler`, contains an Error Trigger and a Format Error Report node.

The formatter extracts:

- Error message.
- Failed node.
- Execution ID.
- Error timestamp.

**Real controlled error-handling test: PASS.**

I created a separate test workflow named `TEST – Solar Error Handler` and deliberately triggered a Code node error. Day 14 received the actual error event and successfully extracted and formatted its details.

This confirms error delivery and formatting from the separate test workflow. Automatic error delivery from a failure inside the main Day 13 Solar AI Agent workflow remains unverified.

The Day 14 error-handler workflow remains inactive. No email or Telegram notifications are connected, and no external write actions are configured. The formatter test confirmed that all four report fields were populated while preserving the original execution data.


## Testing

The following scenarios passed:

| Scenario | Result |
|---|---|
| Approved decision | PASS |
| Rejected decision | PASS |
| Invalid decision | PASS |
| Missing decision | PASS |
| Approval timestamp | PASS |
| Real controlled error delivery to Day 14 | PASS |
| Error message, failed node, execution ID and timestamp extraction | PASS |

Real CRM writes and notification delivery have not been tested. Automatic error delivery from a failure inside the main Day 13 workflow also remains unverified.


## Safety and Limitations

The main workflow remains inactive. Google Sheets access is read-only, and customer record creation and notifications remain disconnected.

The workflow is a portfolio prototype. It has not been presented as a live business deployment, and no financial or operational results are claimed.

## What This Project Demonstrates

- Building AI Agent workflows in n8n.
- Connecting an AI model to tools and memory.
- Structuring AI output.
- Implementing human approval.
- Validating approval decisions.
- Separating error handling from the main workflow.
- Testing workflow branches and documenting limitations.
- Preparing a workflow for controlled handover.

## Author

Ebiowei Peter

GitHub: https://github.com/EbioweiPeter

Repository: https://github.com/EbioweiPeter/n8n-universal-business-automation
