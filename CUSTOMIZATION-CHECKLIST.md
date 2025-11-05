# Website Customization Checklist

Use this checklist to customize your garage door repair website with your actual business information.

## 🔍 Search & Replace Items

### Required Replacements (Search entire project)

- [ ] `[COMPANY NAME]` → Your Company Name
- [ ] `[PHONE NUMBER]` → Your phone display format (e.g., "(555) 123-4567")
- [ ] `[PHONE-NUMBER]` → Your phone link format (e.g., "5551234567")
- [ ] `[EMAIL ADDRESS]` → Your email (e.g., "info@yourcompany.com")
- [ ] `[EMAIL]` → Your email for mailto links
- [ ] `[STREET ADDRESS]` → Your street address
- [ ] `[CITY, STATE ZIP]` → Your city, state, and ZIP code

## 📝 Content Updates

### Navigation (index.html - Line 14)
- [ ] Update logo text/add logo image
- [ ] Verify navigation links match your page structure
- [ ] Update phone number in header

### Hero Section (Line 57)
- [ ] Update main headline if desired
- [ ] Update subtitle text
- [ ] Verify service features (Same-Day, Licensed, 24/7)
- [ ] Update customer statistics (1800+, 15+ years, etc.)
- [ ] Consider adding a background image

### Quote Form (Line 102)
- [ ] Update discount offer (currently 10%)
- [ ] Verify service dropdown options match your services
- [ ] Update form submission behavior (currently shows notification)
- [ ] Connect to email service or CRM

### Services Section (Line 159)
- [ ] Update service descriptions
- [ ] Verify you offer all 6 listed services
- [ ] Update feature lists for each service
- [ ] Add service-specific images if desired

### Why Choose Us (Line 229)
- [ ] Customize feature descriptions
- [ ] Update company-specific benefits
- [ ] Verify all 6 features apply to your business

### Testimonials (Line 275)
- [ ] Replace all placeholder customer names
- [ ] Add real customer reviews
- [ ] Update dates to actual review dates
- [ ] Consider using real customer photos

### Video Testimonials (Line 360)
- [ ] Add actual video embeds (YouTube, Vimeo, etc.)
- [ ] Update video titles and descriptions
- [ ] Replace placeholder with real video content

### Brands Section (Line 391)
- [ ] Verify you service all listed brands
- [ ] Add/remove brands as needed
- [ ] Consider adding actual brand logos

### Contact Section (Line 428)
- [ ] Update address information
- [ ] Update email address
- [ ] Update business hours
- [ ] Verify phone number

### Footer (Line 456)
- [ ] Update company description
- [ ] Add social media links (Facebook, Twitter, Instagram, LinkedIn)
- [ ] Update footer links
- [ ] Add privacy policy and terms of service pages
- [ ] Update copyright year if needed

## 🎨 Design Customization

### Colors (css/style.css - Line 12)
- [ ] Update `--primary-color` (currently orange #FF6B35)
- [ ] Update `--secondary-color` (currently blue #004E89)
- [ ] Update `--accent-color` (currently yellow #FFB627)
- [ ] Test color contrast for accessibility

### Fonts (index.html - Line 8)
- [ ] Keep Inter font or choose alternative
- [ ] Update font family in CSS if changed
- [ ] Verify font weights are available

### Logo
- [ ] Replace icon with actual logo image
- [ ] Update logo styling in CSS
- [ ] Ensure logo is high-resolution for retina displays

## 🖼️ Images to Add

### Hero Section
- [ ] Background image (recommended: 1920x1080px)

### Services Section
- [ ] Service-specific images (6 images)
- [ ] Icon alternatives if desired

### About/Team Section (Optional)
- [ ] Team photos
- [ ] Office/facility photos

### Gallery (Optional - to be added)
- [ ] Before/after project photos
- [ ] Equipment photos

## 🔧 Functionality Setup

### Form Integration
- [ ] Choose email service (EmailJS, Formspree, etc.)
- [ ] Set up form endpoint in js/main.js
- [ ] Test form submission
- [ ] Set up auto-reply email
- [ ] Configure form notifications

### Analytics
- [ ] Add Google Analytics tracking code
- [ ] Set up Google Tag Manager (optional)
- [ ] Add Facebook Pixel (optional)
- [ ] Configure conversion tracking

### SEO Setup
- [ ] Update page title (Line 6)
- [ ] Add meta description
- [ ] Add Open Graph tags for social sharing
- [ ] Add favicon
- [ ] Create sitemap.xml
- [ ] Create robots.txt
- [ ] Add structured data (Schema.org markup)

### Social Media
- [ ] Update Facebook link (Line 476)
- [ ] Update Twitter link (Line 477)
- [ ] Update Instagram link (Line 478)
- [ ] Update LinkedIn link (Line 479)
- [ ] Test all social links

## 📱 Mobile Testing

- [ ] Test on iPhone (Safari)
- [ ] Test on Android (Chrome)
- [ ] Test on iPad/tablets
- [ ] Verify mobile menu works
- [ ] Check form usability on mobile
- [ ] Test phone number click-to-call
- [ ] Verify all buttons are easily clickable

## 🌐 Browser Testing

- [ ] Test in Chrome
- [ ] Test in Firefox
- [ ] Test in Safari
- [ ] Test in Edge
- [ ] Check for any visual issues
- [ ] Verify all animations work

## 🚀 Pre-Launch Checklist

- [ ] All placeholder text replaced
- [ ] All links tested and working
- [ ] Form submission tested
- [ ] Contact information verified
- [ ] Phone numbers tested (click-to-call)
- [ ] Email links tested
- [ ] Social media links added and tested
- [ ] Images optimized for web
- [ ] Favicon added
- [ ] Analytics installed
- [ ] Mobile responsive verified
- [ ] Browser compatibility checked
- [ ] Accessibility checked (alt text, ARIA labels)
- [ ] Page speed tested
- [ ] Spell check completed
- [ ] Legal pages added (Privacy Policy, Terms)

## 📊 Post-Launch Tasks

- [ ] Submit to Google Search Console
- [ ] Submit sitemap to search engines
- [ ] Set up Google My Business
- [ ] Create social media profiles
- [ ] Start collecting real customer reviews
- [ ] Monitor analytics
- [ ] Test contact form weekly
- [ ] Update content regularly

## 🎯 Optional Enhancements

- [ ] Add blog section
- [ ] Add FAQ page
- [ ] Add service area map
- [ ] Add live chat widget
- [ ] Add appointment booking system
- [ ] Add financing information
- [ ] Add customer portal (optional)
- [ ] Add photo gallery
- [ ] Add video gallery
- [ ] Add seasonal promotions banner

---

**Pro Tip**: Use your code editor's "Find and Replace" feature (usually Ctrl+Shift+F or Cmd+Shift+F) to quickly replace all instances of placeholder text across all files.

**Testing Tip**: After making changes, test your website locally before deploying to production. Use browser developer tools (F12) to check for any JavaScript errors.
