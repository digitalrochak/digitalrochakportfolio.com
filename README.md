# Digital Rochak - Official Brand Website & Portfolio

> **Digital Marketer & Marketing Strategist** | Itahari-2, Sunsari, Nepal  
> Website: [https://digitalrochak.com.np](https://digitalrochak.com.np) | WhatsApp: `+977-9817379939` | Email: `digitalrochak.official@gmail.com`

---

## 1. Project Overview

This is the world-class personal portfolio and digital marketing service website custom-engineered for **Digital Rochak**. Built with a modern, high-conversion, dark-themed agency aesthetic inspired by top-tier SaaS and digital growth studios.

### Core Value Pillars
- **Brand Positioning**: Helping businesses grow online through strategic advertising (Meta & Google), local search engine optimization, high-converting lead funnels, creative graphic design, and AI automation.
- **Color Architecture**:
  - Primary Background: `#080D18`
  - Secondary Background: `#101827`
  - Primary Accent: `#3B82F6` (Electric Blue)
  - Secondary Accent: `#06B6D4` (Cyan Glow)
  - Typography: `Plus Jakarta Sans` & `Inter`
  - Text: `#F8FAFC` (Main), `#94A3B8` (Secondary)
  - Borders: `#263449`
- **Performance**: Zero bulky framework overhead, instant page loads, accessible contrast ratios, and semantic HTML5.

---

## 2. Directory Structure

```text
digitalrochak.com.np/
├── index.html              # Home page: Hero dashboard, stats, services overview, process, testimonials, CTA
├── about.html              # About page: Brand story, 3-year timeline, marketing philosophy, categorized skills
├── services.html           # Services page: 6 detailed services, what's included, benefits, FAQ accordion
├── portfolio.html          # Portfolio page: Filterable gallery, interactive case study modals
├── contact.html            # Contact page: Inquiry form, validation, direct phone/email/WhatsApp, map
├── sitemap.xml             # XML search engine sitemap
├── robots.txt              # Search engine crawler directives
├── README.md               # Documentation and maintenance guide
└── assets/
    ├── css/
    │   └── style.css       # Full modular design system and responsive styles
    ├── js/
    │   └── main.js         # Navigation, counters, filters, modal system, WhatsApp links, validation
    └── images/
        ├── brand-logo.jpg  # Official brand logo provided by client
        ├── favicon.svg     # Scalable vector favicon
        └── ...
```

---

## 3. Website Pages & Features

### 1. Home (`index.html`)
- **Sticky Header**: Responsive navigation with mobile drawer, brand logo image, and quick consultation CTA.
- **Hero Section**: High-impact badge, value proposition, and an original SVG-rendered **live analytics dashboard mockup** displaying real-time ROAS, CPL reduction, and campaign performance graphs.
- **Credibility Counters**: Animated milestone indicators (3+ Years Experience, 10+ Projects Completed, 6 Core Services).
- **Core Services Grid**: Highlighting the 6 core services with feature checklists and direct links.
- **Why Work With Me**: 6 value boxes emphasizing data-driven decisions, ROI, and continuous optimization.
- **Selected Projects & Testimonials**: Verified case study previews and editable testimonial slots.
- **High-Conversion CTA Banner**: Direct links to start projects and initiate WhatsApp discussions.

### 2. About (`about.html`)
- **Behind Digital Rochak**: Professional introduction combining creativity, technology, and strategic marketing.
- **Experience Timeline**: 3-year milestone roadmap (Foundations, Search & Local SEO, Full-Funnel & AI Automation).
- **Marketing Philosophy**: Data over assumptions, customer-centric messaging, and radical transparency.
- **Skills Matrix**: Categorized skill chips for Paid Media, Search & SEO, Creative & Funnels, and AI Tools.

### 3. Services (`services.html`)
- Detailed breakdown of all six core disciplines:
  1. **Facebook & Instagram Ads**
  2. **Google Ads**
  3. **Local SEO**
  4. **Lead Generation**
  5. **Graphic Design**
  6. **AI Solutions**
- Each service includes problem solved, comprehensive deliverables, measurable business benefits, and custom pre-filled WhatsApp action buttons.
- **FAQ Accordion**: Answering real client questions regarding budgets, management fees, timelines, and guarantees.

### 4. Portfolio (`portfolio.html`)
- Filterable gallery tabs (All, Meta Ads, Google Ads, Local SEO, Lead Gen, Graphic Design, AI Solutions).
- **Interactive Case Study Modal**: Click any project card to open full challenge, strategy, verified metrics, and tools used without leaving the page.
- Structured editable placeholders ready for new client wins.

### 5. Contact (`contact.html`)
- Direct contact options: Phone (`9817379939`), WhatsApp, and Email (`digitalrochak.official@gmail.com`).
- Comprehensive project inquiry form with validation (Name, Email, Phone, Business, Service dropdown, Budget range, Details).
- Honeypot anti-spam protection.
- Immediate dual submission: Instant confirmation UI with a 1-click option to forward the form details directly to WhatsApp.
- Location map representation for **Itahari-2, Sunsari, Nepal**.

### 6. WhatsApp Integration
- Floating WhatsApp button on **every page** with pulse animation.
- Pre-filled message generator for both general inquiries and service-specific inquiries:
  `https://wa.me/9779817379939?text=Hello%20Digital%20Rochak!...`

---

## 4. Local Preview

To preview the website locally:
1. Open the folder in VS Code or your preferred editor.
2. Use the **Live Server** extension (right-click `index.html` -> "Open with Live Server").
3. Or open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).

---

## 5. Deployment Instructions

### Option A: Free Hosting on Netlify (Recommended)
1. Go to [Netlify.com](https://www.netlify.com/) and sign in.
2. Drag and drop the `digitalrochak.com.np` folder into the Netlify Dashboard.
3. In Domain Management, connect your custom domain `digitalrochak.com.np`.
4. Enable automatic HTTPS (Let's Encrypt SSL provided free).

### Option B: Free Hosting on GitHub Pages
1. Initialize a git repository in the folder:
   ```bash
   git init
   git add .
   git commit -m "Initial release of Digital Rochak brand website"
   ```
2. Create a GitHub repository and push your code:
   ```bash
   git remote add origin https://github.com/<your-username>/digitalrochak.git
   git branch -M main
   git push -u origin main
   ```
3. Go to **Settings > Pages** in your repo, choose the `main` branch, and click **Save**.
4. In the Custom Domain section, input `digitalrochak.com.np`.

### Option C: cPanel or Shared Hosting
1. Compress all files in `digitalrochak.com.np` into a `.zip` archive.
2. Log in to your hosting cPanel -> **File Manager** -> `public_html`.
3. Upload and extract the `.zip` archive.
4. Ensure `index.html` is in the root of `public_html`.

---

## 6. How to Edit Content & Projects

### Adding or Updating a Case Study
Open `assets/js/main.js` and locate the `CASE_STUDY_DATA` object around line 120. You can edit existing entries or add new ones:

```javascript
'case-meta-ads': {
  title: 'Your Project Title Here',
  badge: 'Facebook & Instagram Ads',
  industry: 'E-Commerce / Health / Education',
  challenge: 'Describe the client problem...',
  solution: 'Describe the marketing strategy executed...',
  tools: 'Meta Ads Manager, Pixel, Canva',
  results: [
    { label: 'Inquiry Volume', value: '+310% in 45 Days' },
    { label: 'Cost Per Lead', value: '-42% Reduction' }
  ],
  verifiedNote: 'Verified client milestone.'
}
```

### Connecting Contact Form to Email Backend
The contact form currently validates inputs and provides instant confirmation + a 1-click WhatsApp forward. If you prefer to receive submissions straight into your Gmail inbox, you can connect [Formspree](https://formspree.io) in 30 seconds:

1. Create a free account on [Formspree.io](https://formspree.io) and create a form pointing to `digitalrochak.official@gmail.com`.
2. In `contact.html`, set the form action:
   ```html
   <form id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
3. In `assets/js/main.js`, you can simply allow standard form submission or use `fetch()`.

---

## 7. SEO & Verification Checklist

- [x] Canonical tags added to every HTML file.
- [x] OpenGraph and Twitter Card metadata configured with brand logo.
- [x] JSON-LD Schema (`ProfessionalService`, `LocalBusiness`, GeoCoordinates for Itahari) implemented.
- [x] Responsive viewport and mobile breakpoints tested.
- [x] `sitemap.xml` and `robots.txt` generated.
- [x] Accessible contrast, alt tags, and focus rings.

---

**© 2026 Digital Rochak. All Rights Reserved.**
