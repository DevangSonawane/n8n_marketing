# Google Sheets Integration Setup Guide

## Overview
Configure Google Sheets to track lead performance and campaign ROI.

## Prerequisites
- Google account with Google Sheets access
- Google Cloud project (for OAuth2)

## Step-by-Step Setup

### 1. Create Google Sheet
1. Go to https://sheets.google.com
2. Create a new spreadsheet
3. Name it: **"Lead Tracking Sheet"**
4. Add these columns in Row 1:
   - `timestamp`
   - `name`
   - `email`
   - `company`
   - `source`
   - `campaign`
   - `lead_score`
   - `status`
   - `follow_up_sent`
   - `crm_synced`
5. Format Row 1 as **Header** (bold)
6. Copy the **Sheet ID** from URL:
   - URL format: `https://docs.google.com/spreadsheets/d/SHEET_ID_HERE/edit`
   - Copy the `SHEET_ID_HERE` part

### 2. Create Google Cloud Project (if needed)
1. Go to https://console.cloud.google.com
2. Create new project or select existing
3. Enable **Google Sheets API**:
   - Go to **APIs & Services** → **Library**
   - Search "Google Sheets API"
   - Click **Enable**

### 3. Configure OAuth Consent Screen
1. Go to **APIs & Services** → **OAuth consent screen**
2. Choose **External** (unless you have Google Workspace)
3. Fill in:
   - **App name**: n8n Lead Automation
   - **User support email**: Your email
   - **Developer contact**: Your email
4. Add scopes:
   - `https://www.googleapis.com/auth/spreadsheets`
   - `https://www.googleapis.com/auth/drive.readonly`
5. Add test users (your email) if in testing mode
6. Click **Save and Continue**

### 4. Create OAuth Credentials
1. Go to **APIs & Services** → **Credentials**
2. Click **Create Credentials** → **OAuth client ID**
3. Choose **Web application**
4. Name: `n8n Google Sheets`
5. Authorized redirect URIs:
   - `http://localhost:5678/rest/oauth2-credential/callback`
6. Click **Create**
7. Copy **Client ID** and **Client Secret**

### 5. Create Google Sheets Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** → **Add Credential**
3. Search for **"Google Sheets"**
4. Select **"Google Sheets OAuth2 API"**
5. Fill in:
   - **Client ID**: (from Google Cloud)
   - **Client Secret**: (from Google Cloud)
6. Click **"Connect my account"**
7. Complete OAuth flow in browser
8. Grant permissions to access Google Sheets
9. Click **"Save"**
10. Name it: `Google Sheets Tracking`

### 6. Configure Track Performance Node
1. Open the workflow
2. Click **"Track Performance (Google Sheets)"** node
3. Assign credential: `Google Sheets Tracking`
4. Configure:
   - **Operation**: Append or Update
   - **Document**: Select your "Lead Tracking Sheet"
   - **Sheet**: Sheet1 (or your sheet name)
   - **Columns**: Already mapped in workflow
5. Verify column mappings match your sheet headers

### 7. Test Google Sheets Connection
1. Click on **"Track Performance"** node
2. Click **"Test step"**
3. Check if data appears in your Google Sheet
4. Verify all columns are populated correctly

## Troubleshooting

### Error: "Access denied"
- Verify OAuth consent screen is configured
- Check if test users are added (if in testing mode)
- Re-authenticate OAuth connection

### Error: "Sheet not found"
- Verify Sheet ID is correct
- Check if sheet is shared with your Google account
- Ensure sheet name matches

### Error: "Column not found"
- Verify column headers match exactly (case-sensitive)
- Check if headers are in Row 1
- Ensure no extra spaces in column names

## Alternative: Use Different Sheet Structure
If you want different columns:
1. Modify the workflow node's column mappings
2. Update the `columns.value` section in the node
3. Ensure column names match your sheet headers

## Next Steps
After Google Sheets is configured, proceed to Slack setup.

