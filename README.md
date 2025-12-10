# Ngeli Cyber - Professional Cyber Cafe Services (Mobile-Optimized)

A modern, **mobile-first** cyber cafe booking and payment system integrated with M-Pesa via PayHero. Optimized for smartphones, tablets, and desktop devices.

## 📱 **Mobile-First Design**

This website is specifically optimized for mobile devices with:
- ✅ **Large touch targets** (minimum 44px) for easy tapping
- ✅ **Responsive layouts** that adapt to any screen size
- ✅ **Fast loading** on mobile networks
- ✅ **Swipe-friendly** cart modal from bottom
- ✅ **Auto-formatting** phone numbers
- ✅ **Optimized fonts** for mobile readability
- ✅ **Touch-optimized** quantity selectors
- ✅ **No accidental zoom** on input focus

## 🌟 Features

- **Beautiful Modern Interface** - Sleek tech design that works on any device
- **Service Catalog** - Printing, scanning, typing, lamination, binding, internet, CV writing
- **Shopping Cart System** - Add multiple services before checkout
- **Quantity Selection** - Choose quantity for each service
- **M-Pesa Integration** - Secure STK Push payments via PayHero
- **Real-time Payment Status** - Instant webhook notifications
- **100% Mobile Responsive** - Perfect on phones, tablets, and desktop

## 📍 Business Information

**Ngeli Cyber**
- **Location:** Mogogosiek, Kenya
- **Phone:** +254 705 809 731
- **Email:** taskrewards.help@gmail.com
- **Services:** Full range of cyber cafe services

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
ngeli-cyber-mobile/
├── public/
│   └── index.html          # Mobile-optimized website
├── api/
│   ├── payment.js          # Payment processing serverless function
│   └── callback.js         # Webhook handler
├── package.json            # Node.js dependencies
├── vercel.json             # Vercel configuration
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## 🎯 Quick Deployment to Vercel

### Step 1: Upload to GitHub

1. Create new repository on GitHub: `ngeli-cyber`
2. Upload all project files
3. Commit changes

### Step 2: Deploy to Vercel

1. Go to **https://vercel.com/new**
2. Sign in with GitHub
3. Import your repository
4. **Framework Preset:** Select "Other"
5. Add environment variables (see below)
6. Click **"Deploy"**

### Step 3: Environment Variables

Add these in Vercel Dashboard → Settings → Environment Variables:

```
PAYHERO_USERNAME = (your PayHero API username)
PAYHERO_PASSWORD = (your PayHero API password)
PAYHERO_CHANNEL_ID = 4519
PAYHERO_CALLBACK_URL = https://your-project.vercel.app/api/callback
```

### Step 4: Register Webhook

Contact PayHero support and provide:
```
Webhook URL: https://your-project.vercel.app/api/callback
```

## 🔑 Getting PayHero Credentials

1. Login to **https://app.payhero.co.ke/**
2. Navigate to **Menu (☰) → API Keys**
3. Copy your:
   - API Username
   - API Password
   - Channel ID: **4519**

## 🧪 Testing on Mobile

### On Your Phone:

1. Open: `https://your-project.vercel.app`
2. Browse services (scroll with thumb)
3. Tap quantity buttons (+/-)
4. Tap "Add to Cart"
5. Tap "🛒 Cart" button (top right)
6. Cart slides up from bottom
7. Fill in details:
   - Name: Your Name
   - Phone: 254705809731
   - Email: taskrewards.help@gmail.com
8. Tap "Pay with M-Pesa"
9. Check phone for STK push
10. Enter PIN
11. Payment confirmed! ✅

### Touch-Friendly Features:

- ✅ All buttons minimum 44px (easy to tap)
- ✅ Large quantity selectors
- ✅ Bottom sheet cart modal (natural swipe)
- ✅ Large input fields
- ✅ Auto-format phone numbers
- ✅ Smooth animations
- ✅ No accidental zoom

## 📱 Mobile Optimization Details

### Responsive Breakpoints:

- **Mobile:** < 768px (1 column grid)
- **Tablet:** 768px - 1024px (2 column grid)
- **Desktop:** > 1024px (3 column grid)

### Touch Improvements:

- Minimum touch target: 44x44px
- Haptic feedback via transform animations
- Large, easy-to-read fonts
- Optimized spacing for thumbs
- Bottom sheet modal (natural mobile UX)
- Prevents double-tap zoom
- Smooth scrolling

### Mobile Performance:

- Optimized animations (CSS only)
- Minimal JavaScript
- Fast load times
- Works on 3G networks
- Progressive enhancement

## 💡 Customization

### Change Services & Prices

Edit `public/index.html` and modify service cards:

```html
<div class="service-card">
    <div class="service-icon">🖨️</div>
    <h3>Document Printing</h3>
    <p>Description here</p>
    <div class="price">KES 10</div>
    <!-- ... -->
</div>
```

### Change Colors

Edit CSS variables:

```css
:root {
    --primary: #0066ff;      /* Main blue */
    --secondary: #ff6b35;    /* Orange */
    --accent: #00d9ff;       /* Cyan */
}
```

### Update Contact Info

Already updated with your details:
- Location: Mogogosiek, Kenya
- Phone: +254 705 809 731
- Email: taskrewards.help@gmail.com

## 🔍 Monitoring & Logs

### View Logs in Vercel:

1. Vercel Dashboard → Your Project
2. Click **"Functions"** tab
3. Select function to view logs
4. Real-time monitoring

## 🐛 Troubleshooting

### Payment Not Working:

**Check:**
- Environment variables set correctly
- PayHero credentials are valid
- Phone format: 254XXXXXXXXX
- M-Pesa account active

**Solution:**
- View Vercel function logs
- Test on mobile and desktop
- Verify Channel ID is 4519

### Mobile Display Issues:

**Check:**
- Clear browser cache
- Try different mobile browser
- Check viewport meta tag
- Test in Chrome DevTools mobile view

### Webhook Not Receiving:

**Check:**
- Webhook URL registered with PayHero
- URL format: `https://your-url.vercel.app/api/callback`
- Webhook status: "Active"

## 📊 Adding Database (Optional)

### Using Vercel KV (Redis)

```javascript
import { kv } from '@vercel/kv';

await kv.hset(`payment:${reference}`, {
  customer: name,
  phone,
  amount,
  services,
  timestamp: new Date().toISOString()
});
```

## 💰 Total Cost

```
✅ Vercel Hosting: FREE
✅ GitHub: FREE
✅ SSL Certificate: FREE
✅ Domain: FREE (vercel.app subdomain)
---
Total: $0/month
```

Only pay PayHero transaction fees!

## 📞 Support & Contact

**Ngeli Cyber:**
- 📍 Mogogosiek, Kenya
- 📞 +254 705 809 731
- ✉️ taskrewards.help@gmail.com

**Technical Support:**
- PayHero: https://docs.payhero.co.ke/
- Vercel: https://vercel.com/docs
- M-Pesa: https://www.safaricom.co.ke/mpesa

## 🎉 You're Ready!

Your mobile-optimized cyber cafe website is ready to accept payments!

**Test on your phone:** `https://your-project.vercel.app`

---

**Built with ❤️ for Ngeli Cyber - Mogogosiek, Kenya**
