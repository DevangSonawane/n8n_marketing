# Email/SMTP Integration Setup Guide

## Overview
Configure SMTP to send personalized follow-up emails to leads.

## Prerequisites
- SMTP server access (Gmail, SendGrid, Mailgun, or custom SMTP)
- Email account credentials

## Step-by-Step Setup

### Option 1: Gmail SMTP (Easiest)

#### 1. Enable App Password
1. Go to https://myaccount.google.com
2. Enable **2-Step Verification** (required for app passwords)
3. Go to **Security** → **App passwords**
4. Generate app password for "Mail"
5. Copy the 16-character password

#### 2. Create SMTP Credential in n8n
1. Open n8n: http://localhost:5678
2. Go to **Credentials** → **Add Credential**
3. Search for **"SMTP"**
4. Select **"SMTP"**
5. Configure:
   - **Host**: `smtp.gmail.com`
   - **Port**: `587`
   - **User**: Your Gmail address
   - **Password**: App password (16-char code)
   - **Secure**: TLS
6. Click **"Save"**
7. Name it: `Gmail SMTP`

### Option 2: SendGrid (Recommended for Production)

#### 1. Create SendGrid Account
1. Go to https://sendgrid.com
2. Sign up for free account (100 emails/day free)
3. Verify your email
4. Go to **Settings** → **API Keys**
5. Create API key with **Mail Send** permissions
6. Copy the API key

#### 2. Create SMTP Credential
1. In n8n, create SMTP credential:
   - **Host**: `smtp.sendgrid.net`
   - **Port**: `587`
   - **User**: `apikey`
   - **Password**: Your SendGrid API key
   - **Secure**: TLS
2. Name it: `SendGrid SMTP`

### Option 3: Mailgun

#### 1. Create Mailgun Account
1. Go to https://www.mailgun.com
2. Sign up (free tier available)
3. Verify domain or use sandbox domain
4. Get SMTP credentials from dashboard

#### 2. Create SMTP Credential
1. In n8n, create SMTP credential:
   - **Host**: `smtp.mailgun.org`
   - **Port**: `587`
   - **User**: From Mailgun dashboard
   - **Password**: From Mailgun dashboard
   - **Secure**: TLS
2. Name it: `Mailgun SMTP`

### Option 4: Custom SMTP Server
1. Get SMTP details from your email provider
2. Common settings:
   - **Host**: smtp.yourdomain.com
   - **Port**: 587 (TLS) or 465 (SSL)
   - **User**: Your email address
   - **Password**: Your email password
   - **Secure**: TLS or SSL

### 3. Configure Send Follow-Up Email Node
1. Open the workflow
2. Click **"Send Follow-Up Email"** node
3. Assign credential: Your SMTP credential
4. Configure:
   - **From Email**: Your email address (e.g., `sales@yourcompany.com`)
   - **To Email**: `={{ $json.email }}` (from lead data)
   - **Subject**: Already configured
   - **Message**: Uses AI-generated email content
5. Verify email type: HTML

### 4. Update From Email Address
1. In the node, update **"From Email"** field
2. Use a professional email: `sales@yourcompany.com` or `noreply@yourcompany.com`
3. Ensure this email is verified in your SMTP provider

### 5. Test Email Sending
1. Click on **"Send Follow-Up Email"** node
2. Click **"Test step"**
3. Check your email inbox (and spam folder)
4. Verify email formatting and content

## Troubleshooting

### Error: "Authentication failed"
- Verify username/password are correct
- For Gmail: Use app password, not regular password
- Check if 2FA is enabled (required for Gmail app passwords)

### Error: "Connection timeout"
- Check firewall settings
- Verify SMTP port is open (587 or 465)
- Try different port (587 vs 465)

### Error: "Email not delivered"
- Check spam folder
- Verify "From" email is authenticated
- For SendGrid: Verify sender email in dashboard
- Check email provider's sending limits

### Error: "SSL/TLS error"
- Try switching between TLS and SSL
- Check if port matches security setting (587=TLS, 465=SSL)
- Verify certificate is valid

## Email Best Practices
- Use professional "From" address
- Include unsubscribe link in emails
- Test email deliverability
- Monitor bounce rates
- Comply with CAN-SPAM Act

## Production Recommendations
- Use SendGrid or Mailgun for better deliverability
- Set up SPF, DKIM, and DMARC records
- Monitor email metrics (opens, clicks, bounces)
- Use dedicated IP for high volume

## Next Steps
After Email is configured, proceed to Twilio (SMS) setup (optional).

