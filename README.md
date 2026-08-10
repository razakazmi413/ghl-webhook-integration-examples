# GoHighLevel Webhook Integration Examples

Technical webhook examples for connecting GoHighLevel with AI agents, automation tools, reporting dashboards, and third-party systems.

This repository uses placeholder data only. No client data, API keys, private URLs, or production credentials are included.

## What This Shows

This sample demonstrates how I structure GoHighLevel webhook systems for:

* AI agent workflows
* Lead routing
* CRM integrations
* Appointment and pipeline updates
* Reporting dashboards
* Internal alerts
* Follow-up automation
* External automation tools like Make, Zapier, and n8n

## Common Use Cases

* Send new lead data from GoHighLevel to an AI agent
* Pass customer replies into an external qualification workflow
* Send missed call data to an alert system
* Sync opportunity stage changes with another platform
* Push appointment data into a reporting dashboard
* Trigger follow-up actions based on webhook responses
* Return processed AI data back into GoHighLevel custom fields

## Example GoHighLevel Workflow Structure

1. Workflow trigger fires inside GoHighLevel
2. Trigger can be a form submission, customer reply, missed call, appointment status, tag added, or pipeline stage change
3. Contact and opportunity fields are prepared
4. Webhook sends a structured JSON payload to an external endpoint
5. External system processes the data
6. Result is returned or synced back into GoHighLevel
7. Contact fields, tags, pipeline stage, assigned user, or internal notifications are updated
8. Fallback path runs if the webhook fails or no valid response is received

## Sample Webhook Payload

```json
{
  "event_type": "new_lead",
  "location_id": "{{location.id}}",
  "contact": {
    "id": "{{contact.id}}",
    "first_name": "{{contact.first_name}}",
    "last_name": "{{contact.last_name}}",
    "full_name": "{{contact.name}}",
    "email": "{{contact.email}}",
    "phone": "{{contact.phone}}",
    "source": "{{contact.source}}",
    "tags": "{{contact.tags}}"
  },
  "message": {
    "body": "{{message.body}}",
    "channel": "{{message.channel}}",
    "direction": "inbound"
  },
  "opportunity": {
    "id": "{{opportunity.id}}",
    "pipeline": "{{opportunity.pipeline_name}}",
    "stage": "{{opportunity.pipeline_stage}}",
    "status": "{{opportunity.status}}"
  },
  "assignment": {
    "assigned_user": "{{contact.assigned_user}}"
  }
}
```

## Example AI Agent Request

```json
{
  "contact_id": "{{contact.id}}",
  "lead_source": "{{contact.source}}",
  "response_channel": "{{custom_values.response_channel}}",
  "customer_message": "{{message.body}}",
  "ai_status": "{{contact.ai_status}}",
  "conversation_context": "{{contact.conversation_context}}"
}
```

## Example AI Agent Response

```json
{
  "reply": "Thanks for reaching out. I can help with that. What service are you interested in?",
  "intent": "service_inquiry",
  "qualification_status": "needs_more_info",
  "next_action": "send_reply",
  "handoff_required": false
}
```

## GoHighLevel Update Logic

After the external system responds, GoHighLevel can update:

* Contact response field
* AI status
* Message body
* Qualification status
* Pipeline stage
* Contact tags
* Assigned user
* Internal notification
* Follow-up workflow

## Error Handling

A production webhook setup should include fallback handling.

Common failure points:

* Webhook URL is blank
* Webhook returns an error
* External system times out
* Required contact fields are missing
* AI response is empty
* Wrong response channel is selected
* Contact is unassigned
* Workflow depends on a draft workflow

Recommended fallback logic:

1. Wait for a short processing window
2. Check if a valid response was returned
3. If no response is found, turn AI status off
4. Add an internal alert tag
5. Notify the assigned user or fallback team
6. Create a manual follow-up task
7. Remove processing tags to prevent duplicate loops

## Security Notes

For production systems:

* Never expose API keys in public repositories
* Store private tokens securely
* Use signed webhook requests when possible
* Validate incoming payloads before processing
* Avoid sending unnecessary personal data
* Log only the data needed for debugging
* Use test contacts before enabling live workflows

## Tools Commonly Used

* GoHighLevel
* Make
* Zapier
* n8n
* Webhooks
* REST APIs
* OpenAI or AI agent platforms
* VAPI
* Retell AI
* Twilio
* Mailgun
* Google Sheets
* Looker Studio
* Custom dashboards

## Testing Checklist

Before using a webhook in production:

* Confirm webhook URL is correct
* Confirm required fields are available
* Send a test contact through the workflow
* Check webhook response status
* Confirm payload format is valid JSON
* Confirm external tool receives the data
* Confirm GoHighLevel updates the correct contact
* Confirm fallback path works
* Confirm duplicate workflows are not firing
* Confirm internal alerts go to the correct user

## Purpose

The goal of this repository is to show clean technical thinking around GoHighLevel webhook architecture, AI automation, CRM integrations, and reliable workflow design.
