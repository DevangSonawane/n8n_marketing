# Clearbit Integration Setup Guide

## Overview
Configure Clearbit API for lead enrichment (company info, job title, social profiles).

## Prerequisites
- Clearbit account at https://clearbit.com
- API key from Clearbit dashboard
- Free tier available (limited requests) or paid plan

## Step-by-Step Setup

### 1. Get Clearbit API Key
1. Go to https://dashboard.clearbit.com/api
2. Sign up or log in
3. Navigate to **API Keys** section
4. Copy your API key

### 2. Create HTTP Header Auth Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** → **Add Credential**
3. Search for **"HTTP Header Auth"**
4. Select **"HTTP Header Auth"**
5. Configure:
   - **Header Name**: `Authorization`
   - **Header Value**: `Bearer YOUR_CLEARBIT_API_KEY` (replace with your key)
6. Click **"Save"**
7. Name it: `Clearbit API`

### 3. Assign to Enrich Lead Data Node
1. Open the workflow
2. Click on **"Enrich Lead Data"** node
3. In **"Authentication"** dropdown, select **"Generic Credential Type"**
4. Under **"Generic Auth Type"**, select **"HTTP Header Auth"**
5. Select credential: `Clearbit API`

### 4. Verify Node Configuration
The node should have:
- **URL**: `https://api.clearbit.com/v2/people/find`
- **Method**: GET
- **Query Parameter**: `email={{ $json.email }}`
- **Authentication**: HTTP Header Auth (Clearbit API)

### 5. Test Clearbit Connection
1. Click on **"Enrich Lead Data"** node
2. Click **"Test step"**
3. You should see enriched data or an error message
4. If error: Check API key format (must include "Bearer " prefix)

## Alternative: Skip Clearbit (Use Fallback)
If you don't want to use Clearbit:
1. The node has `onError: "continueRegularOutput"` configured
2. If Clearbit fails, workflow continues with basic lead data
3. You can remove the node or leave it for future use

## Troubleshooting

### Error: "Unauthorized"
- Verify API key is correct
- Ensure "Bearer " prefix is included in header value
- Check Clearbit account status

### Error: "Rate limit exceeded"
- Free tier has limited requests
- Upgrade to paid plan for more requests
- Add retry logic or rate limiting

### Error: "Person not found"
- This is normal - not all emails have Clearbit data
- Workflow continues with basic data (error handling enabled)

## Cost Information
- Free tier: Limited requests per month
- Paid plans: Based on API calls
- Check pricing at clearbit.com/pricing

## Next Steps
After Clearbit is configured (or skipped), proceed to Salesforce setup.

