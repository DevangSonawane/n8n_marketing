# Salesforce Integration Setup Guide

## Overview
Configure Salesforce CRM to sync leads and create tasks automatically.

## Prerequisites
- Salesforce account (Developer, Professional, or Enterprise)
- Admin access to create custom fields
- OAuth2 app configured (or we'll set it up)

## Step-by-Step Setup

### 1. Create Custom Fields in Salesforce
Before configuring n8n, create these custom fields on the Lead object:

1. Log into Salesforce
2. Go to **Setup** (gear icon) → **Object Manager** → **Lead**
3. Click **"Fields & Relationships"** → **"New"**
4. Create these custom fields:

#### Lead_Score__c (Number)
- **Field Label**: Lead Score
- **Field Name**: Lead_Score__c
- **Data Type**: Number
- **Length**: 3
- **Decimal Places**: 0
- **Required**: No

#### Lead_Status__c (Text)
- **Field Label**: Lead Status
- **Field Name**: Lead_Status__c
- **Data Type**: Text
- **Length**: 50
- **Required**: No

#### Lead_Source__c (Text)
- **Field Label**: Lead Source
- **Field Name**: Lead_Source__c
- **Data Type**: Text
- **Length**: 100
- **Required**: No

#### Campaign__c (Text)
- **Field Label**: Campaign
- **Field Name**: Campaign__c
- **Data Type**: Text
- **Length**: 255
- **Required**: No

### 2. Create Connected App in Salesforce
1. Go to **Setup** → **App Manager** → **New Connected App**
2. Fill in:
   - **Connected App Name**: n8n Integration
   - **API Name**: n8n_Integration
   - **Contact Email**: Your email
3. Enable **OAuth Settings**:
   - **Callback URL**: `http://localhost:5678/rest/oauth2-credential/callback`
   - **Selected OAuth Scopes**: 
     - Full access (full)
     - Perform requests on your behalf at any time (refresh_token, offline_access)
4. Click **Save**
5. **Important**: Wait 2-10 minutes for changes to propagate
6. Copy **Consumer Key** and **Consumer Secret**

### 3. Create Salesforce Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** → **Add Credential**
3. Search for **"Salesforce"**
4. Select **"Salesforce OAuth2 API"**
5. Fill in:
   - **Environment**: Production or Sandbox
   - **Consumer Key**: (from Connected App)
   - **Consumer Secret**: (from Connected App)
6. Click **"Connect my account"**
7. Complete OAuth flow in browser
8. Click **"Save"**
9. Name it: `Salesforce CRM`

### 4. Assign to Salesforce Nodes
1. Open the workflow
2. Click **"Sync to CRM (Salesforce)"** node
3. Assign credential: `Salesforce CRM`
4. Verify operation: **Create Lead**
5. Click **"Create Sales Task"** node
6. Assign same credential
7. Verify operation: **Create Task**

### 5. Test Salesforce Connection
1. Click on **"Sync to CRM (Salesforce)"** node
2. Click **"Test step"**
3. Check if lead is created in Salesforce
4. Verify custom fields are populated

## Troubleshooting

### Error: "Invalid login"
- Verify OAuth credentials are correct
- Check if Connected App is active
- Wait 10 minutes after creating Connected App

### Error: "Field does not exist"
- Verify custom fields are created
- Check field API names match exactly
- Ensure fields are accessible to your user profile

### Error: "Insufficient access rights"
- Check user profile permissions
- Verify object-level permissions for Lead
- Check field-level security settings

## Alternative: Use Standard Fields
If you don't want custom fields, modify the workflow to use standard Salesforce fields:
- Use **Lead Source** (standard field) instead of Lead_Source__c
- Use **Description** field for lead score/status
- Or create a custom object for tracking

## Next Steps
After Salesforce is configured, proceed to Google Sheets setup.

