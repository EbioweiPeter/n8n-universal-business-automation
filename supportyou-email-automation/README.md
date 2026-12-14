# SupportYou Business Email Automation

## Project Overview

A reusable n8n workflow for sending business emails through SupportYou's domain using Mailjet SMTP.

## Email Infrastructure

- Business email: `info@supportyou.wwxx.uk`
- Domain authentication: SPF and DKIM verified
- Outgoing email: Mailjet SMTP
- Incoming email: ImprovMX forwarding
- Forwarding destination: `info.ebiowei.peter2@gmail.com`

## n8n Workflow

The workflow contains three nodes:

1. **Manual Trigger:** Starts a controlled execution.
2. **Edit Fields:** Supplies the recipient, subject and message.
3. **Send Email:** Sends the email through Mailjet SMTP.

### Input fields

| Field | Purpose |
|---|---|
| `recipient` | Destination email address |
| `subject` | Email subject |
| `message` | HTML email content |

## Testing Results

- Outgoing email delivery tested successfully.
- Incoming email forwarding tested successfully.
- Dynamic recipient, subject and message tested successfully.
- Gmail inbox receipt confirmed.

## Safety Controls

- Workflow remains inactive.
- Manual execution only.
- No automatic bulk sending.
- SMTP credentials stored securely in n8n.
- No API keys or secret credentials included in this documentation.

## Current Status

The reusable email workflow has passed its controlled delivery test. It is saved but not activated for automatic sending.
