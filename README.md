# 🚀 AI-Powered Lead Follow-Up Automation

An n8n workflow that automates lead management from capture to conversion tracking. It unifies leads from multiple sources, enriches them with AI, qualifies them intelligently, and ensures 100% follow-up rate with personalized communications.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Testing](#testing)
- [Usage](#usage)
- [Workflow Architecture](#workflow-architecture)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

## 🎯 Overview

This workflow solves the critical problem of **leads being generated but never properly followed up**. It provides:

- ✅ **Multi-platform lead capture** - Unifies leads from Facebook, Google Ads, LinkedIn, website forms, WhatsApp, and email
- ✅ **Instant follow-ups** - No more delayed or missed follow-ups
- ✅ **AI-powered personalization** - Scales personalization across all leads
- ✅ **Smart lead qualification** - Automatically scores and prioritizes leads
- ✅ **CRM synchronization** - Keeps all systems in sync
- ✅ **Performance tracking** - Tracks which campaigns actually convert

## ✨ Features

- **Lead Enrichment**: Automatically enriches leads with company data using Clearbit
- **AI Qualification**: Uses GPT-4 to score and qualify leads (0-100 scale)
- **Smart Routing**: Hot leads (≥70) get immediate follow-up, others get scheduled
- **Multi-channel Follow-up**: Email, SMS, and Slack notifications
- **CRM Integration**: Syncs with Salesforce automatically
- **Performance Tracking**: Logs all activity to Google Sheets for analytics

## 📦 Prerequisites

Before you begin, ensure you have:

1. **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
2. **n8n** - Will be installed in the setup steps below
3. **API Keys** for the services you want to use:
   - OpenAI API key (required for AI features)
   - Clearbit API key (optional, for lead enrichment)
   - Salesforce credentials (optional, for CRM sync)
   - Google Sheets access (optional, for tracking)
   - Slack token (optional, for notifications)
   - SMTP credentials (optional, for email)
   - Twilio credentials (optional, for SMS)

## 🚀 Installation

### Step 1: Install n8n

Choose one of the following methods:

#### Option A: Using npx (Recommended for Quick Start)

```bash
npx n8n
```

This will start n8n on `http://localhost:5678`

#### Option B: Global Installation

```bash
npm install -g n8n
n8n start
```

#### Option C: Using Docker

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

#### Option D: Using Docker Compose

Create a `docker-compose.yml`:

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=your-password
    volumes:
      - ~/.n8n:/home/node/.n8n
```

Then run:

```bash
docker-compose up -d
```

### Step 2: Access n8n

1. Open your browser
2. Navigate to: **http://localhost:5678**
3. If this is your first time, you'll be prompted to create an account

## 🏃 Quick Start

### 1. Import the Workflow

1. In n8n, click **"Workflows"** in the left sidebar
2. Click the **"+"** button (top right) or **"Add workflow"**
3. Click **"Import from File"**
4. Select `lead-automation-workflow.json` from this repository
5. Click **"Import"**

The workflow "AI-Powered Lead Follow-Up Automation" should now appear in your workflows list.

### 2. Get Your Webhook URL

1. Click on the imported workflow to open it
2. Click on the **"Webhook Trigger - Lead Capture"** node
3. Click **"Listen for Test Event"** button
4. Copy the webhook URL that appears (e.g., `http://localhost:5678/webhook/lead-capture`)

This URL is where you'll send leads from your various sources.

### 3. Test with Sample Data

You can test the workflow immediately using the test payloads:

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

Or use any payload from `test-payloads.json` file.

## ⚙️ Configuration

The workflow requires credentials to be configured for each integration you want to use. Here's a quick overview - detailed guides are in the `SETUP-GUIDES/` folder.

### Required: OpenAI (for AI features)

1. Get API key from [OpenAI Platform](https://platform.openai.com/api-keys)
2. In n8n: **Credentials** → **Add Credential** → **OpenAI**
3. Enter your API key
4. Assign to nodes: **"AI Lead Qualification"** and **"Generate Personalized Email"**

📖 **Detailed guide**: [SETUP-GUIDES/01-OpenAI-Setup.md](SETUP-GUIDES/01-OpenAI-Setup.md)

### Optional: Clearbit (for lead enrichment)

1. Get API key from [Clearbit](https://clearbit.com/docs)
2. In n8n: **Credentials** → **Add Credential** → **HTTP Header Auth**
3. Header name: `Authorization`
4. Header value: `Bearer YOUR_CLEARBIT_API_KEY`
5. Assign to node: **"Enrich Lead Data"**

📖 **Detailed guide**: [SETUP-GUIDES/02-Clearbit-Setup.md](SETUP-GUIDES/02-Clearbit-Setup.md)

### Optional: Salesforce (for CRM sync)

1. Set up OAuth2 in Salesforce
2. In n8n: **Credentials** → **Add Credential** → **Salesforce OAuth2 API**
3. Follow OAuth2 setup wizard
4. Assign to nodes: **"Sync to CRM (Salesforce)"** and **"Create Sales Task"**

📖 **Detailed guide**: [SETUP-GUIDES/03-Salesforce-Setup.md](SETUP-GUIDES/03-Salesforce-Setup.md)

### Optional: Google Sheets (for tracking)

1. In n8n: **Credentials** → **Add Credential** → **Google Sheets OAuth2**
2. Follow OAuth2 setup
3. Create a Google Sheet with columns: `timestamp`, `name`, `email`, `company`, `source`, `campaign`, `lead_score`, `status`, `follow_up_sent`, `crm_synced`
4. Assign to node: **"Track Performance (Google Sheets)"**

📖 **Detailed guide**: [SETUP-GUIDES/04-Google-Sheets-Setup.md](SETUP-GUIDES/04-Google-Sheets-Setup.md)

### Optional: Slack (for notifications)

1. Create Slack app and get token
2. In n8n: **Credentials** → **Add Credential** → **Slack**
3. Enter your Slack token
4. Assign to node: **"Notify Sales Team (Slack)"**

📖 **Detailed guide**: [SETUP-GUIDES/05-Slack-Setup.md](SETUP-GUIDES/05-Slack-Setup.md)

### Optional: Email/SMTP (for sending emails)

1. In n8n: **Credentials** → **Add Credential** → **SMTP**
2. Configure your SMTP settings (Gmail, SendGrid, etc.)
3. Assign to node: **"Send Follow-Up Email"**

📖 **Detailed guide**: [SETUP-GUIDES/06-Email-SMTP-Setup.md](SETUP-GUIDES/06-Email-SMTP-Setup.md)

### Optional: Twilio (for SMS)

1. Get credentials from [Twilio Console](https://console.twilio.com/)
2. In n8n: **Credentials** → **Add Credential** → **Twilio**
3. Enter Account SID and Auth Token
4. Assign to node: **"Send SMS Follow-Up"**

📖 **Detailed guide**: [SETUP-GUIDES/07-Twilio-SMS-Setup.md](SETUP-GUIDES/07-Twilio-SMS-Setup.md)

### Webhook Configuration

📖 **Detailed guide**: [SETUP-GUIDES/08-Webhook-Configuration.md](SETUP-GUIDES/08-Webhook-Configuration.md)

## 🧪 Testing

### Test the Workflow

1. Open the workflow in n8n
2. Click **"Execute Workflow"** button (top right)
3. Or use the webhook URL with a test payload

### Test Payloads

Use the examples from `test-payloads.json`:

```json
{
  "email": "john.doe@example.com",
  "name": "John Doe",
  "phone": "+1234567890",
  "company": "Acme Corp",
  "source": "facebook",
  "campaign": "Summer 2024 Campaign"
}
```

### Valid Source Values

- `facebook`
- `google-ads`
- `linkedin`
- `website`
- `whatsapp`
- `email`

📖 **End-to-end testing guide**: [SETUP-GUIDES/09-End-to-End-Testing.md](SETUP-GUIDES/09-End-to-End-Testing.md)

## 📊 Usage

### Webhook Payload Format

Send leads to your webhook URL in this format:

```json
{
  "email": "lead@example.com",
  "name": "Lead Name",
  "phone": "+1234567890",
  "company": "Company Name",
  "source": "website",
  "campaign": "Campaign Name"
}
```

### Integration Examples

#### Facebook Lead Ads

```javascript
// In your Facebook Lead Ads webhook handler
{
  "email": lead.email,
  "name": lead.full_name,
  "phone": lead.phone_number,
  "source": "facebook",
  "campaign": lead.campaign_name
}
```

#### Google Ads

```javascript
// In your Google Ads conversion webhook
{
  "email": conversion.email,
  "name": conversion.name,
  "source": "google-ads",
  "campaign": conversion.campaign
}
```

#### Website Form

```javascript
// In your website form submission handler
fetch('YOUR_WEBHOOK_URL', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: formData.email,
    name: formData.name,
    company: formData.company,
    source: "website",
    campaign: "homepage-cta"
  })
});
```

## 🏗️ Workflow Architecture

```
Lead Capture (Webhook)
    ↓
Source Detection (Facebook/Google Ads/LinkedIn/Website)
    ↓
Data Normalization
    ↓
Lead Enrichment (Clearbit API) [Optional]
    ↓
AI Qualification (GPT-4)
    ↓
Lead Routing
    ├─ Hot Leads (Score ≥ 70) → Immediate Follow-up
    │   ├─ Generate Personalized Email (AI)
    │   ├─ Send Email
    │   ├─ Send SMS (Optional)
    │   ├─ Notify Sales Team (Slack)
    │   └─ Sync to CRM
    │
    └─ Warm/Cold Leads → Scheduled Follow-up
        ├─ Schedule Follow-up Task
        └─ Create CRM Task
    ↓
Performance Tracking (Google Sheets)
```

### Lead Scoring

- **Hot Leads** (Score ≥ 70): Immediate follow-up with email, SMS, Slack notification, and CRM sync
- **Warm/Cold Leads** (Score < 70): Scheduled follow-up task created in CRM

## 🎨 Customization

### Lead Scoring Threshold

Edit the **"Is Hot Lead?"** node to change the score threshold (default: 70)

### Follow-up Timing

Edit the **"Schedule Follow-Up"** node to adjust:
- Warm leads: Default 24 hours
- Cold leads: Default 48 hours

### AI Prompts

Modify the system prompts in:
- **"AI Lead Qualification"** node - Adjust scoring criteria
- **"Generate Personalized Email"** node - Change email tone/style

### CRM Fields

Update the **"Sync to CRM"** node to match your CRM's custom fields.

## 🚨 Troubleshooting

### Leads not being captured

- ✅ Check webhook URL is correct
- ✅ Verify webhook is active (green status in n8n)
- ✅ Check payload format matches expected structure
- ✅ Verify webhook is listening (click "Listen for Test Event")

### AI qualification failing

- ✅ Verify OpenAI API key is valid
- ✅ Check API quota/limits in OpenAI dashboard
- ✅ Review error logs in n8n execution history
- ✅ Ensure model is available (GPT-4 or gpt-3.5-turbo)

### CRM sync issues

- ✅ Verify Salesforce OAuth2 credentials are valid
- ✅ Check custom field names match your CRM
- ✅ Review Salesforce API permissions
- ✅ Ensure OAuth token hasn't expired

### Email not sending

- ✅ Verify SMTP credentials are correct
- ✅ Check email service limits/quota
- ✅ Review spam filters
- ✅ Test SMTP connection separately

### Can't access n8n

- ✅ Check if n8n is running: `ps aux | grep n8n` or `docker ps | grep n8n`
- ✅ Verify port 5678 is not in use: `lsof -i :5678`
- ✅ Try different URL: `http://127.0.0.1:5678`
- ✅ Check firewall settings

### Workflow not visible

- ✅ Refresh the page
- ✅ Check "Workflows" tab in sidebar
- ✅ Search for "AI-Powered Lead Follow-Up Automation"
- ✅ Check filters (Active/Inactive)

## 📚 Additional Resources

### Detailed Setup Guides

All integration guides are in the `SETUP-GUIDES/` folder:

- [OpenAI Setup](SETUP-GUIDES/01-OpenAI-Setup.md)
- [Clearbit Setup](SETUP-GUIDES/02-Clearbit-Setup.md)
- [Salesforce Setup](SETUP-GUIDES/03-Salesforce-Setup.md)
- [Google Sheets Setup](SETUP-GUIDES/04-Google-Sheets-Setup.md)
- [Slack Setup](SETUP-GUIDES/05-Slack-Setup.md)
- [Email/SMTP Setup](SETUP-GUIDES/06-Email-SMTP-Setup.md)
- [Twilio SMS Setup](SETUP-GUIDES/07-Twilio-SMS-Setup.md)
- [Webhook Configuration](SETUP-GUIDES/08-Webhook-Configuration.md)
- [End-to-End Testing](SETUP-GUIDES/09-End-to-End-Testing.md)

### External Resources

- [n8n Documentation](https://docs.n8n.io/)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Clearbit API Docs](https://clearbit.com/docs)
- [Salesforce API Docs](https://developer.salesforce.com/docs/apis)

## 🔐 Security Best Practices

1. **Store all API keys in n8n credentials** (never hardcode)
2. **Use environment variables** for sensitive data
3. **Enable webhook authentication** if exposing publicly
4. **Regularly rotate API keys**
5. **Monitor API usage** to prevent abuse
6. **Use HTTPS** for production webhooks

## 📈 Expected Results

After implementing this workflow:

- ✅ **100% follow-up rate** - No leads fall through cracks
- ✅ **< 5 minute response time** - Instant personalized follow-ups
- ✅ **30%+ conversion improvement** - Better lead qualification
- ✅ **Complete campaign ROI visibility** - Track what works
- ✅ **Reduced ad spend waste** - Focus on converting leads

## 📝 License

This project is provided as-is for use with n8n.

## 🤝 Contributing

Feel free to fork, modify, and use this workflow for your own needs. If you make improvements, consider sharing them back!

---

**Version:** 1.0  
**Last Updated:** 2024
