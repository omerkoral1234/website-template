# Quick Start Guide

Get your garage door repair website up and running in 5 simple steps!

## ⚡ 5-Minute Setup

### Step 1: Update Company Information (2 minutes)

Use your code editor's **Find and Replace** (Ctrl+Shift+F or Cmd+Shift+F) to replace these placeholders across all files:

```
Find: [COMPANY NAME]
Replace: Your Garage Door Company

Find: [PHONE NUMBER]
Replace: (555) 123-4567

Find: [PHONE-NUMBER]
Replace: 5551234567

Find: [EMAIL ADDRESS]
Replace: info@yourgaragedoor.com

Find: [EMAIL]
Replace: info@yourgaragedoor.com

Find: [STREET ADDRESS]
Replace: 123 Main Street

Find: [CITY, STATE ZIP]
Replace: Anytown, ST 12345
```

### Step 2: Customize Your Services (1 minute)

Open `index.html` and update the services section (starting around line 159) with your actual services. The template includes:
- Garage Door Repair
- Door Installation
- Opener Services
- Spring Replacement
- Maintenance Service
- Emergency Service

Keep the ones you offer, remove or modify others.

### Step 3: Add Real Testimonials (1 minute)

Replace the placeholder testimonials (starting around line 275) with real customer reviews. Each testimonial needs:
- Customer name
- Review text
- Date

### Step 4: Update Colors (Optional - 1 minute)

If you want to match your brand colors, edit `css/style.css` at the top:

```css
:root {
    --primary-color: #FF6B35;      /* Your primary brand color */
    --secondary-color: #004E89;    /* Your secondary brand color */
    --accent-color: #FFB627;       /* Your accent color */
}
```

### Step 5: Test Your Website

1. Open `index.html` in your web browser
2. Click all navigation links
3. Test the mobile menu (resize browser)
4. Submit the quote form
5. Test the phone number link
6. Check all sections

## 🚀 Deploy to Live Server

### Option 1: GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Enable GitHub Pages
5. Your site is live!

### Option 2: Netlify (Free)
1. Sign up at netlify.com
2. Drag and drop your project folder
3. Your site is live instantly!

### Option 3: Traditional Hosting
1. Use FTP client (FileZilla, etc.)
2. Upload all files to public_html or www folder
3. Your site is live!

## 📋 Pre-Launch Checklist

Before making your site public:

- [ ] All placeholder text replaced
- [ ] Phone number tested (click-to-call works)
- [ ] Email address tested
- [ ] Form submission tested
- [ ] Mobile responsive checked
- [ ] All links work
- [ ] Testimonials are real
- [ ] Business hours are correct
- [ ] Services list is accurate

## 🎨 Optional Enhancements

### Add a Favicon
Add this to the `<head>` section of index.html:
```html
<link rel="icon" type="image/png" href="favicon.png">
```

### Add Analytics
Add Google Analytics before the closing `</head>` tag:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Connect the Form to Email

#### Using Formspree (Easiest)
1. Sign up at formspree.io
2. Get your form endpoint
3. Update the form in index.html:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

#### Using EmailJS
1. Sign up at emailjs.com
2. Add EmailJS library before closing `</body>`:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
```
3. Update the form handler in `js/main.js`

## 📱 Test on Mobile

1. Open on your phone
2. Test the mobile menu
3. Try submitting the form
4. Click the phone number
5. Check all sections scroll properly

## 🔍 SEO Setup

### Add Meta Tags
Add these in the `<head>` section of index.html:

```html
<meta name="description" content="Professional garage door repair, installation, and maintenance. Same-day service, licensed technicians, 24/7 emergency service. Call for a free quote!">
<meta name="keywords" content="garage door repair, garage door installation, emergency garage door, [your city]">
<meta name="author" content="[Your Company Name]">

<!-- Open Graph for Social Media -->
<meta property="og:title" content="[Company Name] - Professional Garage Door Services">
<meta property="og:description" content="Same-day garage door repair and installation. Licensed, insured, and trusted by 1800+ customers.">
<meta property="og:image" content="https://yourwebsite.com/og-image.jpg">
<meta property="og:url" content="https://yourwebsite.com">
```

### Create robots.txt
Create a file named `robots.txt` in your root directory:
```
User-agent: *
Allow: /

Sitemap: https://yourwebsite.com/sitemap.xml
```

## 🎯 Marketing Tips

### After Launch:
1. **Google My Business**: Claim your business listing
2. **Social Media**: Share on Facebook, Instagram, Twitter
3. **Local Directories**: List on Yelp, Angie's List, etc.
4. **Customer Reviews**: Ask satisfied customers for Google reviews
5. **Business Cards**: Include your website URL
6. **Email Signature**: Add website link
7. **Vehicle Wraps**: Display your website URL
8. **Print Ads**: Include website in all advertising

## 🛠️ Common Customizations

### Change the Hero Background
Add a background image in `css/style.css` under `.hero`:
```css
.hero {
    background-image: url('../images/hero-bg.jpg');
    background-size: cover;
    background-position: center;
}
```

### Add a Photo Gallery
Create a new section in index.html after the services section:
```html
<section class="gallery-section">
    <div class="container">
        <h2>Our Recent Projects</h2>
        <div class="gallery-grid">
            <img src="images/project1.jpg" alt="Project 1">
            <img src="images/project2.jpg" alt="Project 2">
            <!-- Add more images -->
        </div>
    </div>
</section>
```

### Add Live Chat
Sign up for Tawk.to (free) or similar and add their code before closing `</body>` tag.

## 📞 Support Resources

### Learning Resources:
- **HTML**: w3schools.com/html
- **CSS**: w3schools.com/css
- **JavaScript**: javascript.info

### Tools:
- **Image Optimization**: tinypng.com
- **Color Picker**: coolors.co
- **Icon Library**: fontawesome.com
- **Fonts**: fonts.google.com

## 💡 Pro Tips

1. **Keep it Simple**: Don't overcomplicate initially
2. **Mobile First**: Most traffic will be mobile
3. **Fast Loading**: Optimize images (under 200KB each)
4. **Clear CTAs**: Make it easy to contact you
5. **Real Photos**: Use actual project photos when possible
6. **Update Regularly**: Fresh content improves SEO
7. **Test Everything**: Click every link before launch
8. **Backup**: Keep a backup of your files

## 🎉 You're Ready to Launch!

Your professional garage door repair website is ready to generate leads and grow your business. Remember to:

1. ✅ Replace all placeholders
2. ✅ Test on multiple devices
3. ✅ Connect your form
4. ✅ Add analytics
5. ✅ Verify contact info
6. ✅ Deploy to hosting

**Need Help?** Check the other documentation files:
- `README.md` - Complete project documentation
- `CUSTOMIZATION-CHECKLIST.md` - Detailed customization guide
- `FEATURES-OVERVIEW.md` - All features explained

---

**Good luck with your new website! 🚀**
