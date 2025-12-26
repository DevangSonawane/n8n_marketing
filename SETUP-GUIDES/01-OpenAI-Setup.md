# OpenAI Integration Setup Guide

## Overview
Configure OpenAI for AI-powered lead qualification and personalized email generation.

## Prerequisites
- OpenAI API account at https://platform.openai.com
- API key generated
- Billing configured (if using paid models)

## Step-by-Step Setup

### 1. Get OpenAI API Key
1. Go to https://platform.openai.com/api-keys
2. Click "Create new secret key"
3. Copy the API key (save it securely - you won't see it again)

### 2. Create Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** (left sidebar)
3. Click **"Add Credential"**
4. Search for **"OpenAI"**
5. Select **"OpenAI"** credential type
6. Enter your API key
7. Click **"Save"**
8. Name it: `OpenAI API Key`

### 3. Assign to AI Nodes
1. Open the workflow: "AI-Powered Lead Follow-Up Automation"
2. Click on **"AI Lead Qualification"** node
3. In the right panel, under **"Credential"**, select `OpenAI API Key`
4. Click on **"Generate Personalized Email"** node
5. Assign the same credential

### 4. Configure AI Nodes

#### AI Lead Qualification Node
- **Model**: GPT-4 (or gpt-3.5-turbo for cost savings)
- **Temperature**: 0.7 (balanced creativity/consistency)
- **Max Tokens**: 500
- **Prompt**: Already configured for lead scoring

#### Generate Personalized Email Node
- **Model**: GPT-4 (or gpt-3.5-turbo)
- **Temperature**: 0.8 (more creative for emails)
- **Max Tokens**: 300
- **Prompt**: Already configured for email generation

### 5. Test OpenAI Connection
1. Click on **"AI Lead Qualification"** node
2. Click **"Test step"** or **"Execute Node"**
3. You should see a response from OpenAI
4. If error: Check API key and billing status

## Troubleshooting

### Error: "Invalid API key"
- Verify API key is correct
- Check if key has proper permissions
- Ensure no extra spaces in key

### Error: "Insufficient quota"
- Check billing status at platform.openai.com
- Add payment method if needed
- Verify account has credits

### Error: "Model not found"
- Ensure you have access to GPT-4
- Try gpt-3.5-turbo as alternative
- Check model availability in your region

## Cost Optimization Tips
- Use gpt-3.5-turbo instead of GPT-4 for cost savings (90% cheaper)
- Reduce maxTokens if responses are too long
- Monitor usage at platform.openai.com/usage

## Next Steps
After OpenAI is configured, proceed to Clearbit setup.

