# Slack Integration Setup Guide

## Overview
Configure Slack to send notifications to sales team when hot leads are detected.

## Prerequisites
- Slack workspace with admin access
- Ability to create Slack apps

## Step-by-Step Setup

### 1. Create Slack App
1. Go to https://api.slack.com/apps
2. Click **"Create New App"**
3. Choose **"From scratch"**
4. Fill in:
   - **App Name**: Lead Automation Notifications
   - **Workspace**: Select your workspace
5. Click **"Create App"**

### 2. Configure Bot Token Scopes
1. In your Slack app, go to **"OAuth & Permissions"** (left sidebar)
2. Scroll to **"Scopes"** → **"Bot Token Scopes"**
3. Add these scopes:
   - `chat:write` - Send messages
   - `channels:read` - View channel information
   - `groups:read` - View private channel information (if needed)
4. Scroll up and click **"Install to Workspace"**
5. Authorize the app
6. Copy the **"Bot User OAuth Token"** (starts with `xoxb-`)

### 3. Create Channel for Notifications
1. In Slack, create a channel: `#sales-leads` (or use existing)
2. Invite your Slack bot to the channel:
   - Type `/invite @Lead Automation Notifications` in the channel
3. Get the Channel ID:
   - Right-click channel → **"View channel details"**
   - Or use: https://api.slack.com/methods/conversations.list
   - Channel ID format: `C1234567890`

### 4. Create Slack Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** → **Add Credential**
3. Search for **"Slack"**
4. Select **"Slack"**
5. Enter:
   - **Access Token**: Your Bot User OAuth Token (`xoxb-...`)
6. Click **"Save"**
7. Name it: `Slack Sales Notifications`

### 5. Configure Notify Sales Team Node
1. Open the workflow
2. Click **"Notify Sales Team (Slack)"** node
3. Assign credential: `Slack Sales Notifications`
4. Configure:
   - **Resource**: Message
   - **Operation**: Post
   - **Channel**: Enter channel ID or name (e.g., `C1234567890` or `#sales-leads`)
   - **Message Text**: Already configured with lead details
5. Test the message format

### 6. Set Environment Variable (Alternative)
If you prefer using environment variables:
1. In n8n, go to **Settings** → **Environment Variables**
2. Add: `SLACK_SALES_CHANNEL` = `C1234567890` (your channel ID)
3. The node already uses: `={{ $env.SLACK_SALES_CHANNEL }}`

### 7. Test Slack Notification
1. Click on **"Notify Sales Team (Slack)"** node
2. Click **"Test step"**
3. Check Slack channel for test message
4. Verify formatting looks good

## Troubleshooting

### Error: "channel_not_found"
- Verify channel ID is correct
- Ensure bot is invited to the channel
- Check if channel is public or private (may need different permissions)

### Error: "not_authed"
- Verify bot token is correct
- Check if token starts with `xoxb-`
- Re-install app if token expired

### Error: "missing_scope"
- Verify all required scopes are added
- Re-install app after adding scopes
- Check OAuth & Permissions page

## Message Customization
You can customize the Slack message in the node:
- Edit the `text` parameter
- Use Slack formatting: *bold*, _italic_, `code`
- Add emojis for visual appeal
- Include links to CRM or lead details

## Next Steps
After Slack is configured, proceed to Email/SMTP setup.

