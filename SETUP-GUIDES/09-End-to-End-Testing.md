# End-to-End Testing Guide

## Overview
Test the complete lead automation workflow with sample data to verify all integrations work correctly.

## Prerequisites
- All integrations configured (OpenAI, Clearbit, Salesforce, Google Sheets, Slack, Email, Twilio)
- Workflow is active
- Webhook is configured

## Test Data
Use sample payloads from `test-payloads.json`:

```json
{
  "email": "john.doe@example.com",
  "name": "John Doe",
  "phone": "+1234567890",
  "company": "Tech Solutions Inc",
  "source": "facebook",
  "campaign": "Q1 2024 Facebook Campaign"
}
```

## Step-by-Step Testing

### 1. Send Test Webhook
```bash
curl -X POST http://localhost:5678/webhook/lead-capture \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "test@example.com",
    "name": "Test User",
    "phone": "+1234567890",
    "company": "Test Company",
    "source": "website",
    "campaign": "Test Campaign"
  }'
```

### 2. Monitor Execution
1. Go to **Executions** tab in n8n
2. Find the latest execution
3. Click on it to see detailed flow
4. Verify each node executes successfully

### 3. Verify Each Integration

#### ✅ Data Normalization
- Check "Normalize Lead Data" node output
- Verify all fields are properly formatted
- Ensure source detection works

#### ✅ Lead Enrichment (Clearbit)
- Check "Enrich Lead Data" node
- Verify company data is enriched (if available)
- If fails, workflow should continue (error handling)

#### ✅ AI Qualification
- Check "AI Lead Qualification" node
- Verify lead score is generated (0-100)
- Verify status is set (Hot/Warm/Cold)
- Check insights are provided

#### ✅ Lead Routing
- Check "Is Hot Lead?" node
- Verify routing logic (score >= 70 = Hot)
- Check both paths (Hot vs Warm/Cold)

#### ✅ Email Generation & Sending
- Check "Generate Personalized Email" node
- Verify AI-generated email content
- Check "Send Follow-Up Email" node
- Verify email was sent (check inbox)

#### ✅ CRM Sync
- Check "Sync to CRM (Salesforce)" node
- Verify lead created in Salesforce
- Check custom fields are populated:
  - Lead_Score__c
  - Lead_Status__c
  - Lead_Source__c
  - Campaign__c

#### ✅ Slack Notification
- Check "Notify Sales Team (Slack)" node
- Verify message posted in Slack channel
- Check message formatting

#### ✅ SMS (if configured)
- Check "Send SMS Follow-Up" node
- Verify SMS sent to phone number
- Check message content

#### ✅ Google Sheets Tracking
- Check "Track Performance (Google Sheets)" node
- Verify row added to sheet
- Check all columns are populated:
  - timestamp
  - name
  - email
  - company
  - source
  - campaign
  - lead_score
  - status
  - follow_up_sent
  - crm_synced

### 4. Test Different Lead Types

#### Test Hot Lead (Score >= 70)
Use a lead that should score high:
```json
{
  "email": "ceo@fortune500.com",
  "name": "John CEO",
  "company": "Fortune 500 Company",
  "source": "linkedin",
  "campaign": "Enterprise Campaign"
}
```
Expected: Immediate email, SMS, Slack notification, CRM sync

#### Test Warm Lead (Score < 70)
Use a basic lead:
```json
{
  "email": "user@smallbusiness.com",
  "name": "Jane User",
  "company": "Small Business",
  "source": "website",
  "campaign": "General Campaign"
}
```
Expected: Scheduled follow-up, CRM task created

### 5. Test Error Handling
1. Test with invalid email (should handle gracefully)
2. Test with missing Clearbit data (should continue)
3. Test with Salesforce connection error (should log error)
4. Verify workflow doesn't crash on errors

## Validation Checklist

- [ ] Webhook receives data correctly
- [ ] Data normalization works
- [ ] Lead enrichment works (or fails gracefully)
- [ ] AI qualification generates score and status
- [ ] Hot leads get immediate follow-up
- [ ] Warm/Cold leads get scheduled follow-up
- [ ] Email is generated and sent
- [ ] CRM lead is created with all fields
- [ ] Slack notification is sent
- [ ] SMS is sent (if configured)
- [ ] Google Sheets row is added
- [ ] All data flows correctly end-to-end
- [ ] Error handling works for failures

## Common Issues & Fixes

### AI Qualification Returns Invalid JSON
- Check AI prompt format
- Verify model is responding correctly
- Add JSON parsing error handling

### Email Not Sending
- Verify SMTP credentials
- Check spam folder
- Verify "From" email is authenticated

### CRM Sync Fails
- Verify Salesforce custom fields exist
- Check OAuth token is valid
- Verify field API names match

### Google Sheets Not Updating
- Verify sheet ID is correct
- Check OAuth permissions
- Verify column names match

### Slack Notification Not Sending
- Verify bot is in channel
- Check channel ID is correct
- Verify bot token is valid

## Performance Testing
1. Send multiple leads in quick succession
2. Monitor execution times
3. Check for rate limiting issues
4. Verify system handles load

## Next Steps
After successful testing, update documentation with actual webhook URLs and configuration details.

