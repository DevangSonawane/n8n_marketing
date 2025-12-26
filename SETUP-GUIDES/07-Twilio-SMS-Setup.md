# Twilio SMS Integration Setup Guide (Optional)

## Overview
Configure Twilio to send SMS notifications for hot leads (optional feature).

## Prerequisites
- Twilio account at https://www.twilio.com
- Phone number purchased in Twilio
- Account SID and Auth Token

## Step-by-Step Setup

### 1. Create Twilio Account
1. Go to https://www.twilio.com/try-twilio
2. Sign up for free account
3. Verify your phone number
4. Get trial phone number (or purchase one)

### 2. Get Twilio Credentials
1. Log into Twilio Console: https://console.twilio.com
2. Find your credentials on the dashboard:
   - **Account SID**: Starts with `AC...`
   - **Auth Token**: Click to reveal
3. Copy both values

### 3. Get Phone Number
1. In Twilio Console, go to **Phone Numbers** → **Manage** → **Active numbers**
2. Copy your Twilio phone number (format: +1234567890)
3. Note: Trial accounts have limitations

### 4. Create Twilio Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** → **Add Credential**
3. Search for **"Twilio"**
4. Select **"Twilio"**
5. Fill in:
   - **Account SID**: Your Account SID
   - **Auth Token**: Your Auth Token
6. Click **"Save"**
7. Name it: `Twilio SMS`

### 5. Configure Send SMS Follow-Up Node
1. Open the workflow
2. Click **"Send SMS Follow-Up"** node
3. Assign credential: `Twilio SMS`
4. Configure:
   - **Operation**: Create
   - **Resource**: Message
   - **From**: Your Twilio phone number (e.g., `+1234567890`)
   - **To**: `={{ $json.phone }}` (from lead data)
   - **Message**: Already configured
5. Verify message includes opt-out instructions

### 6. Test SMS Sending
1. Click on **"Send SMS Follow-Up"** node
2. Click **"Test step"**
3. Check your phone for test message
4. Verify message format

## Important: SMS Regulations
- **Opt-out required**: Messages must include "Reply STOP to opt out"
- **Consent needed**: Only send to leads who provided phone numbers
- **Compliance**: Follow TCPA regulations (US) or local SMS laws
- **Cost**: Twilio charges per SMS sent

## Troubleshooting

### Error: "Invalid phone number"
- Verify phone number format: +1234567890 (with country code)
- Remove spaces, dashes, parentheses
- Ensure number is in E.164 format

### Error: "Unauthorized"
- Verify Account SID and Auth Token
- Check if credentials are correct
- Ensure account is active

### Error: "Trial account limitation"
- Trial accounts can only send to verified numbers
- Upgrade to paid account for production use
- Verify recipient numbers in Twilio console

### Error: "Insufficient balance"
- Add funds to Twilio account
- Check pricing at twilio.com/pricing
- Monitor usage in Twilio console

## Cost Considerations
- Twilio charges per SMS (varies by country)
- US: ~$0.0075 per SMS
- International: Varies by country
- Monitor usage to control costs

## Alternative: Skip SMS
If you don't want SMS functionality:
1. The node is optional - workflow works without it
2. You can disable the node or remove the connection
3. Hot leads will still get email and Slack notifications

## Next Steps
After Twilio is configured (or skipped), proceed to Webhook configuration.

