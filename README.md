# Garage Door Repair Website

A professional, modern, and fully responsive website template for garage door repair and installation businesses. This template features a clean design with all the essential sections needed for a service-based business.

## 🎯 Project Overview

This website is designed to help garage door repair companies establish a strong online presence with a professional, conversion-focused design. The template includes all necessary sections to showcase services, build trust, and generate leads.

## ✨ Features

### Currently Completed Features

- ✅ **Fixed Navigation Bar** - Sticky header with company logo, navigation links, phone number, and CTA button
- ✅ **Mobile-Responsive Design** - Fully optimized for desktop, tablet, and mobile devices
- ✅ **Hero Section** - Eye-catching banner with headline, service badges, call-to-action buttons, and customer statistics
- ✅ **Quote Request Form** - Professional form with 10% discount badge for new customers
- ✅ **Services Section** - Grid layout showcasing 6 main services with icons and feature lists
- ✅ **Why Choose Us Section** - 6 feature cards highlighting company benefits (prompt service, skilled technicians, transparent pricing, etc.)
- ✅ **Customer Testimonials** - Grid of 6 customer reviews with star ratings and Google badges
- ✅ **Video Testimonials Section** - Placeholder area for video testimonials
- ✅ **Brands Section** - Grid displaying all major garage door brands serviced
- ✅ **Contact CTA Section** - Final conversion section with contact information and call-to-action
- ✅ **Footer** - Comprehensive footer with links, contact info, and social media links
- ✅ **Smooth Animations** - Scroll-triggered animations for cards and sections
- ✅ **Form Validation** - Client-side validation with user-friendly error messages
- ✅ **Mobile Menu** - Slide-in mobile navigation menu
- ✅ **Scroll-to-Top Button** - Floating button for easy navigation
- ✅ **Phone Number Formatting** - Automatic US phone number formatting in form

## 📁 File Structure

```
/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # All styles and responsive design
├── js/
│   └── main.js        # JavaScript functionality
└── README.md          # Project documentation
```

## 🎨 Design Features

### Color Scheme
- **Primary Color**: Orange (#FF6B35) - Used for CTAs and accents
- **Secondary Color**: Deep Blue (#004E89) - Professional and trustworthy
- **Accent Color**: Golden Yellow (#FFB627) - For highlights and badges
- **Success Color**: Green (#28A745) - For success indicators
- **Dark Color**: Dark Navy (#1A1A2E) - For footer and text

### Typography
- **Font Family**: Inter (via Google Fonts)
- **Weights Used**: 300, 400, 500, 600, 700, 800
- Modern, clean, and highly readable

### Layout
- **Container Width**: Max 1200px
- **Responsive Breakpoints**:
  - Desktop: 1024px+
  - Tablet: 768px - 1023px
  - Mobile: < 768px

## 🔧 Customization Guide

### Replace Placeholders

All placeholder content is marked with square brackets. Search and replace the following:

1. **Company Information**:
   - `[COMPANY NAME]` - Your company name
   - `[PHONE NUMBER]` - Your phone number (display format)
   - `[PHONE-NUMBER]` - Your phone number (link format, no spaces)
   - `[EMAIL ADDRESS]` - Your email address
   - `[EMAIL]` - Your email (for mailto links)
   - `[STREET ADDRESS]` - Your street address
   - `[CITY, STATE ZIP]` - Your city, state, and ZIP code

2. **Content**:
   - Replace placeholder customer names in testimonials
   - Update testimonial text with real customer reviews
   - Add actual video testimonial embeds in the video section
   - Update service descriptions to match your offerings
   - Add your brand logos in the brands section

3. **Images**:
   - Currently uses icon placeholders
   - Add your actual images and photos
   - Recommended hero background image
   - Service-specific photos
   - Team photos for credibility

### Color Customization

Edit CSS variables in `css/style.css`:

```css
:root {
    --primary-color: #FF6B35;      /* Change main brand color */
    --secondary-color: #004E89;    /* Change secondary brand color */
    --accent-color: #FFB627;       /* Change accent color */
    /* ... more colors ... */
}
```

### Font Customization

Change the font in the `<head>` of `index.html` and update CSS:

```html
<link href="https://fonts.googleapis.com/css2?family=Your-Font:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
```

## 📱 Sections Overview

### 1. Navigation
- Fixed top navigation
- Company logo
- Navigation links (Home, Services, Testimonials, About, Contact)
- Phone number display
- "Get Free Quote" CTA button
- Mobile hamburger menu

### 2. Hero Section
- Large heading with company value proposition
- 5-star rated badge
- Service features badges (Same-Day, Licensed, 24/7)
- Two CTA buttons (Get Free Quote, Call Now)
- Customer statistics (1800+ customers, 15+ years, 100% satisfaction)

### 3. Quote Request Form
- 10% discount badge for new customers
- Form fields: Name, Email, Phone, Service Type, Address, Message
- Service dropdown with 7 options
- Benefits list (Free inspection, Transparent pricing, etc.)
- Form validation and success notification

### 4. Services Section
- 6 service cards in responsive grid:
  - Garage Door Repair
  - Door Installation
  - Opener Services
  - Spring Replacement
  - Maintenance Service
  - Emergency Service
- Each card includes icon, description, and feature list

### 5. Why Choose Us Section
- 6 feature cards:
  - Prompt And Professional
  - Highly Skilled Technicians
  - Transparent Pricing
  - Licensed & Insured
  - Satisfaction Guaranteed
  - 24/7 Availability

### 6. Testimonials Section
- 6 customer reviews
- Star ratings
- Google review badges
- Customer names and dates
- Responsive grid layout

### 7. Video Testimonials
- 3 video placeholder cards
- Click handlers for video playback
- Video descriptions

### 8. Brands Section
- Grid of 8 major garage door brands:
  - Chamberlain
  - LiftMaster
  - Genie
  - Clopay
  - Amarr
  - Wayne Dalton
  - Overhead Door
  - Raynor

### 9. Contact CTA Section
- Final conversion push
- Contact information display
- Multiple contact methods
- Business hours

### 10. Footer
- Company description
- Social media links
- Quick navigation links
- Services list
- Contact information
- Copyright and legal links

## 🚀 JavaScript Features

### Interactive Elements
- Mobile menu toggle
- Smooth scrolling to quote form
- Form submission with validation
- Success/error notifications
- Phone number auto-formatting
- Email validation
- Scroll-triggered animations
- Active navigation highlighting
- Scroll-to-top button
- Navbar shadow on scroll

### Form Handling
```javascript
// Form submits locally with console logging
// To connect to backend, modify the form submission handler in js/main.js
```

## 🎯 Conversion Optimization Features

1. **Multiple CTAs** - Strategically placed throughout the page
2. **Social Proof** - Customer statistics, testimonials, and ratings
3. **Trust Signals** - Licensed, insured, satisfaction guaranteed
4. **Urgency** - 10% off for new customers, same-day service
5. **Easy Contact** - Multiple ways to get in touch (form, phone, email)
6. **Mobile-First** - Optimized for mobile users
7. **Fast Loading** - Minimal dependencies, optimized code

## 📋 Features Not Yet Implemented

### Recommended Future Enhancements

- [ ] **Backend Integration** - Connect form to email or CRM system
- [ ] **Image Gallery** - Add before/after project photos
- [ ] **Blog Section** - Add SEO-optimized blog for content marketing
- [ ] **Service Area Map** - Interactive map showing service coverage
- [ ] **Live Chat** - Add customer support chat widget
- [ ] **Appointment Booking** - Calendar integration for scheduling
- [ ] **Financing Information** - Payment plans and financing options
- [ ] **FAQ Section** - Common questions and answers
- [ ] **Google Reviews Integration** - Auto-pull real Google reviews
- [ ] **Analytics Integration** - Google Analytics, Facebook Pixel tracking
- [ ] **A/B Testing** - Test different headlines and CTAs
- [ ] **Schema Markup** - Add structured data for better SEO

## 🔐 SEO Recommendations

1. **Meta Tags** - Add meta description, keywords, Open Graph tags
2. **Alt Text** - Add descriptive alt text to all images
3. **Heading Structure** - Already uses proper H1-H3 hierarchy
4. **Mobile Optimization** - Already responsive
5. **Page Speed** - Already optimized with minimal dependencies
6. **Schema Markup** - Add LocalBusiness schema
7. **XML Sitemap** - Generate and submit to search engines

## 📞 Contact Form Integration

To connect the form to your email or CRM:

1. **Using EmailJS**:
```javascript
// Add EmailJS library and configure in main.js
```

2. **Using Backend API**:
```javascript
// Modify the form submission in main.js to POST to your API
```

3. **Using Form Services** (Formspree, Netlify Forms, etc.):
```html
<!-- Add service-specific attributes to form element -->
```

## 🌐 Deployment

This is a static website and can be deployed to:
- **GitHub Pages** - Free hosting
- **Netlify** - Free tier with custom domain
- **Vercel** - Free tier with excellent performance
- **Traditional Web Hosting** - Upload via FTP

## 📊 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox and Grid
- **JavaScript (ES6+)** - Interactive functionality
- **Font Awesome 6.4.0** - Icons
- **Google Fonts** - Inter font family

## 📝 License

This template is provided as-is for commercial and personal use. Feel free to customize and modify as needed for your business.

## 🤝 Support

For customization help or questions about this template, refer to the inline code comments or standard web development documentation.

---

**Note**: This is a static website template with placeholder content. All company names, contact information, and testimonials should be replaced with your actual business information before going live.
