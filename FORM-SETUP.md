# 📧 Form Setup Guide

## ✅ Form is Already Configured!

The contact form is set up to send emails to: **zeejaber2025@gmail.com**

## 🚀 One-Time Activation (First Form Submission Only)

When the **first person submits** the form:

1. **FormSubmit will send a confirmation email** to `zeejaber2025@gmail.com`
2. **Click the activation link** in that email
3. **Done!** All future submissions will come through automatically

## 📨 How It Works

### For Visitors:
1. Fill out the form (select Selling/Buying/Both)
2. Click Submit
3. See a success message
4. **Their email becomes the reply-to address**

### For Zeina:
1. Receive email notification at `zeejaber2025@gmail.com`
2. Email contains all form details:
   - Name, Phone, Email
   - Interest (Selling/Buying/Both)
   - Property details (if selling)
   - Budget & preferences (if buying)
   - Additional message
3. **Click "Reply" to respond directly to the client**
4. Email conversation starts automatically!

## 🎯 Email Format

Subject: `🏠 New Lead from ZeinaJaber.com`

The email will show all form data in a clean table format.

## 🔧 Advanced Options (Optional)

### Change Email Address:
Edit line 921 in `index.html`:
```html
<form action="https://formsubmit.co/NEW-EMAIL@example.com" method="POST"...
```

### Customize Email Subject:
Edit line 924 in `index.html`:
```html
<input type="hidden" name="_subject" value="Your Custom Subject">
```

### Change Success Redirect URL:
Edit line 927 in `index.html`:
```html
<input type="hidden" name="_next" value="https://yourdomain.com/?success=true">
```

## ✨ Features Included

✅ Spam protection (honeypot field)  
✅ No CAPTCHA required  
✅ Professional email formatting  
✅ Automatic reply-to setup  
✅ Success message display  
✅ Mobile-friendly  
✅ 100% Free, no limits  

## 🆘 Troubleshooting

**Form not sending?**
- Make sure you activated the form by clicking the link in the first confirmation email
- Check spam folder for confirmation email
- Verify email address is correct in line 921

**Want to use a different email service?**
- Web3Forms: More customization, requires API key
- SendGrid: Enterprise solution
- Resend: Developer-friendly, requires backend

---

**Need help?** The form is ready to go - just submit a test and activate it!
