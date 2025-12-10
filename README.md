# Ngeli Cyber - Professional Cyber Cafe Services

A modern, professional cyber cafe booking and payment system integrated with M-Pesa via PayHero. Built for Vercel deployment with Node.js serverless functions.

## 🌟 Features

- **Beautiful Modern Interface** - Tech-forward design with smooth animations
- **Service Catalog** - Printing, photocopying, scanning, typing, lamination, binding, internet, CV writing
- **Shopping Cart System** - Add multiple services before checkout
- **Quantity Selection** - Choose quantity for each service
- **M-Pesa Integration** - Secure STK Push payments via PayHero
- **Real-time Payment Status** - Instant webhook notifications
- **Mobile Responsive** - Works perfectly on all devices
- **Free Hosting** - Runs on Vercel's free tier

## 🚀 Services Offered

| Service | Price | Description |
|---------|-------|-------------|
| **Document Printing (B/W)** | KES 10/page | High-quality black & white printing |
| **Color Printing** | KES 50/page | Vibrant color prints |
| **Photocopying** | KES 5/copy | Fast and affordable copies |
| **Document Scanning** | KES 20/page | Digital copies sent to email |
| **Typing Services** | KES 50/page | Professional document typing |
| **Lamination (A4)** | KES 30/page | Protect important documents |
| **Spiral Binding** | KES 150/document | Professional binding |
| **Internet Services** | KES 50/hour | High-speed internet access |
| **CV Writing** | KES 500/CV | Professional CV/Resume writing |

## 📁 Project Structure

```
ngeli-cyber/
├── public/
│   └── index.html          # Main website (homepage + cart + checkout)
├── api/
│   ├── payment.js          # Payment processing serverless function
│   └── callback.js         # Webhook handler for PayHero notifications
├── package.json            # Node.js dependencies
├── vercel.json             # Vercel configuration
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## 🎯 Quick Deployment to Vercel

### Step 1: Upload to GitHub

1. Create new repository on GitHub
2. Upload all project files
3. Commit changes

### Step 2: Deploy to Vercel

1. Go to **https://vercel.com**
2. Sign up/login with GitHub
3. Click **"Add New..." → "Project"**
4. Import your GitHub repository
5. **Framework Preset:** Select "Other"
6. Add environment variables (see below)
7. Click **"Deploy"**

### Step 3: Environment Variables

Add these in Vercel Dashboard → Settings → Environment Variables:

```
PAYHERO_USERNAME = (your PayHero API username)
PAYHERO_PASSWORD = (your PayHero API password)
PAYHERO_CHANNEL_ID = 4519
PAYHERO_CALLBACK_URL = https://your-project.vercel.app/api/callback
```

**Important:** Replace `your-project` with your actual Vercel project URL!

### Step 4: Register Webhook in PayHero

1. Login to **https://app.payhero.co.ke/**
2. Go to **Settings → Webhooks**
3. Add: `https://your-project.vercel.app/api/callback`
4. Save and activate

## 🔑 Getting PayHero Credentials

1. **Login to PayHero:** https://app.payhero.co.ke/
2. **Navigate to API Keys:**
   - Click Menu (☰)
   - Select "API Keys" or "Developer"
3. **Copy Credentials:**
   - API Username
   - API Password
   - Channel ID (from Payment Channels section)

## 🧪 Testing

1. Open your Vercel URL: `https://your-project.vercel.app`
2. Browse services and add to cart
3. Click "Cart" button
4. Fill in details:
   - Name: Test User
   - Phone: 254712345678 (your M-Pesa number)
   - Email: your@email.com (optional)
5. Click "Pay with M-Pesa"
6. Check phone for STK push
7. Enter M-Pesa PIN
8. Payment confirmed! ✅

## 💡 Customization

### Change Services & Prices

Edit `public/index.html` and find the services section. Each service card looks like this:

```html
<div class="service-card">
    <div class="service-icon">🖨️</div>
    <h3>Document Printing</h3>
    <p>High-quality printing services</p>
    <div class="service-price">
        <div>
            <div class="price">KES 10</div>
            <div class="price-label">per page</div>
        </div>
    </div>
    <!-- ... rest of card -->
</div>
```

### Change Colors

Edit CSS variables in `public/index.html`:

```css
:root {
    --primary: #0066ff;        /* Main blue color */
    --secondary: #ff6b35;      /* Orange accent */
    --accent: #00d9ff;         /* Cyan accent */
    --dark: #0a0e27;           /* Background */
}
```

### Change Business Info

Edit the footer section in `public/index.html`:

```html
<div class="footer-section">
    <h3>Contact</h3>
    <p>📍 Nairobi, Kenya</p>
    <p>📞 +254 712 345 678</p>
    <p>✉️ info@ngelicyber.com</p>
</div>
```

## 🔍 Monitoring & Logs

### View Payment Logs

1. Vercel Dashboard → Your Project
2. Click **"Functions"** tab
3. Select **"payment"** function
4. View real-time logs

### View Webhook Logs

1. Same as above
2. Select **"callback"** function
3. Check for payment confirmations

## 🐛 Troubleshooting

### Payment Not Working

**Check:**
- Environment variables set correctly in Vercel
- PayHero credentials are valid
- Phone number format: 254XXXXXXXXX
- M-Pesa account has sufficient balance

**Solution:**
1. Review Vercel function logs for errors
2. Test PayHero API directly
3. Verify Channel ID is correct (4519)

### Webhook Not Receiving Callbacks

**Check:**
- Webhook URL registered in PayHero
- URL format: `https://your-project.vercel.app/api/callback`
- Webhook status: "Active"

**Solution:**
1. Update callback URL in PayHero dashboard
2. Redeploy on Vercel after changing env variables
3. Make test payment to trigger webhook

### Deployment Errors

**Common Issue:** Environment variable error

**Solution:**
- Ensure `vercel.json` doesn't have `env` section
- Add all variables through Vercel Dashboard
- Redeploy after adding variables

## 📊 Adding Database (Optional)

### Using Vercel KV (Redis)

```javascript
import { kv } from '@vercel/kv';

// In callback.js
await kv.hset(`payment:${reference}`, {
  amount,
  phone,
  status: 'success',
  timestamp: new Date().toISOString()
});
```

### Using Vercel Postgres

```javascript
import { sql } from '@vercel/postgres';

await sql`
  INSERT INTO payments (reference, amount, phone, status)
  VALUES (${reference}, ${amount}, ${phone}, 'success')
`;
```

## 📧 Adding Notifications (Optional)

### Email (Resend)

```javascript
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

await resend.emails.send({
  from: 'noreply@ngelicyber.com',
  to: customerEmail,
  subject: 'Payment Confirmed',
  html: `Your payment of KES ${amount} has been confirmed!`
});
```

### SMS (Africa's Talking)

```javascript
const AfricasTalking = require('africastalking')({
  apiKey: process.env.AT_API_KEY,
  username: process.env.AT_USERNAME
});

const sms = AfricasTalking.SMS;

await sms.send({
  to: [phone],
  message: `Payment confirmed! KES ${amount}. Receipt: ${receiptNumber}`
});
```

## 🔒 Security Best Practices

- ✅ Never commit `.env` files
- ✅ Use HTTPS only (Vercel provides this)
- ✅ Validate all user inputs
- ✅ Store credentials in environment variables
- ✅ Enable CORS properly
- ✅ Verify webhook authenticity in production

## 💰 Cost Breakdown

```
Vercel Hosting: $0 (FREE)
GitHub: $0 (FREE)
SSL Certificate: $0 (FREE via Vercel)
PayHero: Transaction fees only
---
Total: $0/month + payment processing fees
```

## 📞 Support

**Ngeli Cyber:**
- 📍 Nairobi, Kenya
- 📞 +254 712 345 678
- ✉️ info@ngelicyber.com

**Technical Support:**
- PayHero Docs: https://docs.payhero.co.ke/
- Vercel Docs: https://vercel.com/docs
- M-Pesa Support: https://www.safaricom.co.ke/mpesa

## 📄 License

MIT License - Free to use and modify for your business!

## 🎉 You're Ready!

Your professional cyber cafe website is ready to accept payments!

Share your Vercel URL with customers: `https://your-project.vercel.app`

---

**Built with ❤️ for Ngeli Cyber**
