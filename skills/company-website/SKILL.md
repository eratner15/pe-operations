# Company Website & Landing Page

description: Develop a professional company website or deal-specific landing page for a PE firm or portfolio company. Covers firm branding, team bios, investment criteria, portfolio showcase, and contact forms. Triggers on "company website", "build website", "landing page", "firm website", "portfolio company site", or "web presence".

## Workflow

### Step 1: Define Scope

- **Type:** PE firm website, portfolio company site, deal-specific landing page, or LP portal
- **Purpose:** Brand presence, deal marketing, talent recruiting, LP communications
- **Audience:** Founders/sellers, intermediaries, LPs, management candidates, general public
- **Pages needed:** Home, About/Team, Investment Criteria, Portfolio, Contact, News (select as applicable)
- **Branding:** Logo, colors, fonts (if available), or design from scratch
- **Hosting:** Cloudflare Pages, Vercel, Netlify, or client's existing infrastructure

### Step 2: PE Firm Website Structure

**Home Page**
- Firm tagline and value proposition (1-2 sentences)
- Investment highlights: sectors, check size, geography
- Featured portfolio companies (logos or cards)
- Recent news or press mentions
- Contact CTA

**About / Team**
- Firm history and philosophy (2-3 paragraphs)
- Partner bios with photos: background, expertise, board seats
- Investment team bios: experience, sector focus
- Advisory board (if applicable)

**Investment Criteria**
- Sectors of focus with brief thesis for each
- Target company profile: revenue, EBITDA, geography, ownership type
- What we look for: management quality, market position, growth potential
- How we operate: value creation approach, governance philosophy

**Portfolio**
- Current portfolio companies: logo, name, sector, brief description
- Notable exits: company, entry/exit dates, outcome narrative
- Case studies (1-2 detailed examples of value creation)

**Contact**
- Office location(s)
- Key contact information
- Form for deal submissions (name, email, company, brief description)
- Media/press inquiries

### Step 3: Portfolio Company Website

**When building for a portco:**
- Company overview and products/services
- Leadership team
- Careers page
- Customer testimonials or case studies
- Contact and request-a-demo/quote

### Step 4: Technical Implementation

**Stack:**
- Static HTML/CSS/JS (deployed to Cloudflare Pages or equivalent)
- Responsive design (mobile-first)
- Fast loading (<2s on 3G)
- SEO fundamentals: meta tags, structured data, sitemap
- Contact form → email notification (via Resend, SendGrid, or native)
- Analytics: Cloudflare Web Analytics or Google Analytics

**Design Principles:**
- Clean, professional aesthetic (not flashy — PE firms should look serious)
- Navy/dark tones with white space
- High-quality photography or professional illustrations
- Typography: serif for headlines (gravitas), sans-serif for body (readability)
- Minimal animation — subtle transitions only

### Step 5: Output

1. Complete HTML/CSS/JS files ready to deploy
2. Content document (.md) with all copy for client review before build
3. Deployment instructions for chosen hosting platform
4. Post-launch checklist: DNS, SSL, analytics, form testing, mobile QA

## Quality Standards

- All pages must render correctly on mobile, tablet, and desktop
- Page load time <3 seconds
- Contact form must work and send notifications
- No placeholder text ("Lorem ipsum") in final output
- All team bios must be reviewed by the individuals before publishing
- SSL/HTTPS required — no exceptions
