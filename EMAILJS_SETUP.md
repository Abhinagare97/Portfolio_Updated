# EmailJS Setup Guide

## 🚀 Quick Setup Steps

### 1. Create EmailJS Account
- Go to [https://www.emailjs.com](https://www.emailjs.com)
- Sign up for a free account (200 emails/month)

### 2. Add Email Service
- In your EmailJS dashboard, click "Email Services"
- Click "Add New Service"
- Choose your email provider (Gmail, Outlook, Yahoo, etc.)
- Follow the setup instructions
- **Copy your Service ID**

### 3. Create Email Template
- Go to "Email Templates" in your dashboard
- Click "Create New Template"  
- Use this template structure:

```
Subject: New Portfolio Contact from {{from_name}}

Hello {{to_name}},

You have received a new message from your portfolio website:

Name: {{from_name}}
Email: {{from_email}}

Message:
{{message}}

---
This message was sent from your portfolio contact form.
```

- **Copy your Template ID**

### 4. Get Public Key
- Go to "Account" > "General"
- Find your **Public Key**

### 5. Update Environment Variables
Update the `.env` file with your actual values:

```env
VITE_EMAILJS_SERVICE_ID=service_xxxxxxx
VITE_EMAILJS_TEMPLATE_ID=template_xxxxxxx
VITE_EMAILJS_PUBLIC_KEY=xxxxxxxxxxxxxxxxx
```

### 6. Restart Development Server
```bash
npm run dev
```

## ✅ Test Your Contact Form
1. Fill out the contact form on your portfolio
2. Check your email inbox
3. You should receive the message!

## 🔧 Troubleshooting
- **"Failed to send"**: Check your Service ID, Template ID, and Public Key
- **No email received**: Check spam folder, verify email service setup
- **CORS errors**: Make sure you're using the correct public key

## 📊 Monitor Usage
- Check your EmailJS dashboard for delivery statistics
- Free tier: 200 emails/month
- Upgrade for higher limits if needed

Your contact form is now fully functional! 🎉