# Webhook Configuration Guide

## Overview
Configure and activate the webhook trigger to receive leads from external sources.

## Step-by-Step Setup

### 1. Activate Webhook Node
1. Open the workflow: "AI-Powered Lead Follow-Up Automation"
2. Click on **"Webhook Trigger - Lead Capture"** node
3. Verify configuration:
   - **HTTP Method**: POST
   - **Path**: `lead-capture`
   - **Response Mode**: When Last Node Finishes
4. Click **"Listen for Test Event"** button
5. Copy the **Webhook URL** that appears
   - Format: `http://localhost:5678/webhook/lead-capture`
   - Or: `https://your-n8n-instance.com/webhook/lead-capture`

### 2. Save and Activate Workflow
1. Click **"Save"** button (top right)
2. Toggle **"Active"** switch to ON (top right)
3. Workflow is now live and listening for webhooks

### 3. Test Webhook with Sample Data
Use curl or Postman to test:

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

### 4. Verify Webhook is Working
1. Check n8n **Executions** tab
2. You should see a new execution
3. Click on it to see the workflow running
4. Verify data flows through all nodes

## Webhook URL for Production

### Local Development
- URL: `http://localhost:5678/webhook/lead-capture`
- Only accessible from your machine
- Use for testing

### Production Deployment
For production, you need:
1. **Public URL**: Use n8n Cloud or deploy with public domain
2. **HTTPS**: Required for security
3. **Authentication**: Consider adding webhook authentication

### Adding Webhook Authentication (Optional)
1. In webhook node, go to **Options**
2. Enable **Authentication**
3. Choose method:
   - **Header Auth**: Add custom header with secret
   - **Basic Auth**: Username/password
   - **Query Auth**: Secret in URL parameter

## Integration Examples

### Website Form Integration
Add to your website form submission:

```javascript
fetch('http://localhost:5678/webhook/lead-capture', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: formData.email,
    name: formData.name,
    phone: formData.phone,
    company: formData.company,
    source: 'website',
    campaign: 'homepage-cta'
  })
});
```

### Facebook Lead Ads
1. In Facebook Ads Manager, set up webhook
2. Use your webhook URL
3. Map Facebook fields to webhook payload

### Google Ads
1. Use Google Ads conversion tracking
2. Set up webhook in conversion action
3. Map conversion data to webhook payload

### Zapier/Make.com Integration
1. Create webhook action in Zapier/Make
2. Use your n8n webhook URL
3. Map data fields

## Webhook Payload Format

Required fields:
```json
{
  "email": "required",
  "name": "required",
  "source": "required (facebook|google-ads|linkedin|website|whatsapp|email)",
  "campaign": "optional"
}
```

Optional fields:
```json
{
  "phone": "optional",
  "company": "optional"
}
```

## Troubleshooting

### Webhook not receiving data
- Verify workflow is **Active**
- Check webhook URL is correct
- Ensure HTTP method is POST
- Check n8n is running

### "Connection refused" error
- n8n must be running
- Check if port 5678 is accessible
- For production: Ensure domain/port is publicly accessible

### "404 Not Found" error
- Verify webhook path is correct
- Check workflow is saved and active
- Ensure webhook node is enabled

### Data not flowing through workflow
- Check node configurations
- Verify credentials are set
- Review execution logs for errors

## Security Best Practices
1. **Use HTTPS** in production
2. **Add authentication** for public webhooks
3. **Validate payload** structure
4. **Rate limiting** to prevent abuse
5. **Monitor** webhook usage

## Next Steps
After webhook is configured and tested, proceed to end-to-end testing.

