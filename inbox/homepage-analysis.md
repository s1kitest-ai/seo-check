# SEO Analysis: Homepage

**Analyzed URL:** https://www.foto-kreil.de/
**Analysis Date:** 2026-03-12
**Page Type:** Homepage

---

## Executive Summary

The homepage of Foto Kreil serves as the main entry point for this German photography studio located in Zeitz. Built on Jekyll 4.0.0 using the Jekyll Doc Theme, the site presents a professional photography studio offering services including portraits, weddings, passports, baby photography, and more.

**Overall SEO Score: 65/100**

---

## 1. Technical SEO Analysis

### 1.1 Page Speed & Performance
- **HTML Size:** 6.2 KB (139 lines)
- **CSS/JS:** Using combined/minified CSS with PageSpeed optimization
- **External Resources:** Bootstrap, jQuery, Font Awesome, Lightbox
- **PageSpeed:** Using mod_pagespeed (observed from rewritten URLs)
- **Performance Issues:** Inline eval() calls detected (mod_pagespeed artifacts)

### 1.2 HTML Validation
- **DOCTYPE:** HTML5 ✓
- **Language:** German (de-DE) ✓
- **Viewport:** Responsive meta tag present ✓
- **X-UA-Compatible:** IE=edge for legacy support

### 1.3 Canonical URL
- **Canonical:** http://0.0.0.0:4000/ (development URL - **CRITICAL ISSUE**)
- Should be: https://www.foto-kreil.de/

---

## 2. Meta Tags Analysis

### 2.1 Title Tag
- **Current:** `Foto Kreil – Das Fotoatelier am Zeitzer Rathaus. | Foto Kreil – Das Fotoatelier am Zeitzer Rathaus.`
- **Length:** ~100 characters
- **Issues:** Duplicate title text, redundant branding
- **Recommendation:** `Foto Kreil – Fotoatelier am Zeitzer Rathaus | Professionelle Fotografie`

### 2.2 Meta Description
- **Current:** `Foto Kreil – Das Fotoatelier am Zeitzer Rathaus.`
- **Length:** 56 characters (too short)
- **Issues:** Generic, lacks call-to-action, not optimized for keywords
- **Recommendation:** Include services (Hochzeit, Portrait, Babyfotos), location, CTA, 150-160 characters

### 2.3 Open Graph Tags
- og:title present ✓
- og:description present ✓
- og:url present ✓ (development URL)
- og:site_name present ✓
- og:type present ✓
- og:locale present ✓
- **Issues:** All URLs use development URL (0.0.0.0:4000)

### 2.4 Twitter Cards
- twitter:card: summary ✓
- twitter:title present ✓
- **Missing:** twitter:description, twitter:image

---

## 3. Header Structure (H1-H6)

### H1 Tags
- **1 H1 present:** `Foto Kreil – Das Fotoatelier am Zeitzer Rathaus.`
- ✓ Proper single H1 usage
- ✓ Contains primary keyword

### H2 Tags
- `Willkommen` (line 90)
- ✓ Proper hierarchy maintained

### Other Headers
- No additional H3-H6 tags found
- Consider adding service names as subsections

---

## 4. Content Analysis

### 4.1 Main Content
The homepage features:
- Hero section with main tagline: "Vom Babyshooting bis hin zur Hochzeit, ob im Studio oder im Freien, wir schaffen Erinnerungen mit Begeisterung."
- Welcome section with descriptive paragraph about the studio
- Three showcase images:
  - E-Passbild
  - Kleinkindfotografie (Baby photography)
  - Hochzeitsfotografie (Wedding photography)
  - Portraitfotografie

### 4.2 Content Quality
**Strengths:**
- Clear value proposition
- Service categories visually represented
- Professional tone appropriate for photography business

**Weaknesses:**
- Limited textual content (only ~100 words)
- No keyword-rich body content
- Missing service descriptions
- No calls-to-action
- No testimonials or social proof

### 4.3 Keywords Present
- Brand: "Foto Kreil"
- Location: "Zeitzer Rathaus"
- Services implied: Babyshooting, Hochzeit, Portrait
- Missing: Targeted keyword phrases, long-tail keywords

---

## 5. Image Analysis

### 5.1 Images Found (7 total)
1. Logo (logonav.png) - 70x? pixels
2. E-Passbild (epassbild.jpg)
3. Kleinkind (kleinkind.jpg)
4. Hochzeit (galerie_00073.jpg)
5. Portrait (galerie_00055.jpg)
6. Pagespeed placeholder for Gallery

### 5.2 Image SEO Issues
- **Alt Attributes:** Present but generic ✗
  - `"E-Passbild - wir sind dabei"` ✓ descriptive
  - `"Kleinkindfotografie"` ✓
  - `"Hochzeitsfotografie"` ✓
  - `"Portraitfotografie"` ✓
- **File Names:** Using generic names (galerie_000XX.jpg) - not SEO friendly
- **Missing:** Structured data (ImageObject schema)
- **Optimization:** Using PageSpeed for optimization (pagespeed.ce.*)
- **Gallery Page:** 81 images in portfolio with poor naming

### 5.3 Image Performance
- Using responsive images (`class="img-responsive"`)
- PageSpeed automatic optimization enabled
- Lightbox.js integrated for gallery

---

## 6. Navigation & Internal Linking

### 6.1 Navigation Menu
**Pages linked in main nav:**
- Über uns (/ueber.html)
- E-Passbild (/epassbild.html)
- Unsere Leistungen (/leistungen.html)
- Galerie (/galerie.html)
- Kontakt (/kontakt.html)
- Impressum (/impressum.html)

✓ Clear navigation structure
✓ All important pages linked
**Missing:** HTML sitemap

### 6.2 Internal Links
- Logo links to `/`
- No contextual internal links within body content
- Footer: Powered by link only

**Recommendation:** Add internal links from homepage content to service pages

---

## 7. Schema Markup

### 7.1 Structured Data
- **WebSite schema** present (JSON-LD) ✓
  - type: WebSite
  - name: "Foto Kreil – Das Fotoatelier am Zeitzer Rathaus."
  - description, headline, url

**Missing:**
- LocalBusiness schema (critical for local SEO)
- Organization schema
- BreadcrumbList
- Individual page-specific schemas

---

## 8. Mobile Optimization

### 8.1 Responsive Design
- ✓ Viewport meta tag present
- ✓ Bootstrap responsive classes (col-md-*, col-sm-*)
- ✓ Navbar with mobile toggle
- ✓ Img-responsive classes

### 8.2 Mobile UX
- Fixed-top navigation
- Touch-friendly links
- Responsive grid layout
- **Hidden:** Search form (`display: none`)

---

## 9. Additional Technical Factors

### 9.1 Security
- No HTTPS indicator found (using PageSpeed without SSL hints)
- Check if site runs on HTTPS

### 9.2 XML Sitemap
- Referenced RSS feed: `/feed.xml` (line 32)
- **Missing:** Dedicated XML sitemap.xml
- Recommendation: Generate and submit sitemap

### 9.3 Robots.txt
- Not detected - should be created

### 9.4 Favicon
- Present: `/favicon.png` ✓
- Optimized via PageSpeed

### 9.5 CSS/JS Optimization
- Combined/minified CSS ✓
- Combined JS files ✓
- Uses mod_pagespeed for further optimization
- jQuery and Bootstrap loaded

### 9.6 Accessibility
- Logo has alt text ✓
- Navigation has sr-only labels ✓
- Missing: ARIA labels, heading hierarchy improvements

---

## 10. Content Gaps & Missing Elements

1. **Blog/News section** - missing content marketing opportunity
2. **Testimonials/Reviews** - no social proof
3. **Service descriptions** - only mentioned in navigation, not on homepage
4. **Contact information** - not visible on homepage (only in footer)
5. **Call-to-actions** - no "Book Now" or "Contact Us" buttons
6. **Schema markup** - missing LocalBusiness
7. **Video content** - could showcase portfolio
8. **Trust signals** - certifications, awards, associations

---

## 11. Competitive Analysis Notes

As a local photography studio in Zeitz, Germany:
- Target keywords: "Fotograf Zeitz", "Fotoatelier Zeitz", "Hochzeitsfotograf Zeitz", "Passbilder Zeitz", "Portraitfotograf"
- Should optimize for local SEO with NAP consistency
- Gallery with 81+ images is strength
- Missing Google My Business integration indicators

---

## 12. Recommendations Priority

### Critical (Fix Immediately)
1. ✅ Fix canonical URL - replace development URL with live URL
2. ✅ Generate XML sitemap and submit to Google Search Console
3. ✅ Create robots.txt file
4. ✅ Implement LocalBusiness schema markup
5. ✅ Add Google Analytics if not present

### High Priority
1. Improve meta title - remove duplication, target keywords
2. Write compelling meta description (150-160 chars with CTA)
3. Add Twitter card meta description and image
4. Include contact information in footer with structured data
5. Add service-specific schema markup to service pages
6. Create comprehensive footer with:
   - Full address
   - Phone/email
   - Business hours
   - Social media links

### Medium Priority
1. Expand homepage content with keyword-rich service descriptions
2. Add testimonials section
3. Create blog/content section
4. Optimize image filenames before uploading
5. Add alt text to all images (currently minimal)
6. Implement breadcrumbs
7. Add HTML sitemap page
8. Create dedicated landing pages for key services:
   - Hochzeitsfotografie Zeitz
   - Porträtfotograf Zeitz
   - Babyfotografie Zeitz
   - Passbilder Zeitz

### Lower Priority
1. Add FAQ schema
2. Implement video content
3. Add Instagram feed integration
4. Create portfolio category pages
5. Add client booking/contact form
6. Implement live chat

---

## 13. SEO Checklists

### On-Page SEO Checklist
- [ ] Unique title tag (target keyword + brand)
- [ ] Unique meta description with CTA
- [ ] Proper H1 hierarchy
- [ ] Keyword-rich content above fold
- [ ] Alt text on all images
- [ ] Internal linking strategy
- [ ] Canonical tags correct

### Technical SEO Checklist
- [ ] HTTPS enforced
- [ ] XML sitemap
- [ ] robots.txt
- [ ] No broken links (verify)
- [ ] PageSpeed score >85
- [ ] Mobile-friendly test passed
- [ ] Schema markup complete
- [ ] Structured data testing valid

### Local SEO Checklist
- [ ] NAP consistency (Name, Address, Phone)
- [ ] Google My Business claimed
- [ ] LocalBusiness schema
- [ ] Reviews/testimonials displayed
- [ ] Location-specific keywords
- [ ] Embedded Google Maps
- [ ] Local directory citations

---

## 14. Performance Metrics to Track

1. **Core Web Vitals:**
   - LCP (Largest Contentful Paint)
   - FID (First Input Delay)
   - CLS (Cumulative Layout Shift)

2. **Organic Traffic** by keyword
3. **Bounce Rate** on homepage
4. **Time on Page**
5. **Pages per Session**
6. **Conversion Rate** (contact form submissions, calls)

---

## 15. Target Keywords for This Page

**Primary:**
- "Fotograf Zeitz"
- "Fotoatelier Zeitz"
- "Hochzeitsfotograf Zeitz"
- "Porträtfotograf Zeitz"

**Secondary:**
- "Fotostudio Zeitz"
- "Babyfotograf Zeitz"
- "Passbilder Zeitz"
- "Professionelle Fotografie Zeitz"

---

## Conclusion

The Foto Kreil website is a well-structured, content-focused photography portfolio with a solid technical foundation using Jekyll and Bootstrap. However, significant SEO improvements are needed in meta tags, schema markup, content depth, and local SEO optimization. The site has strong visual assets but lacks the content and technical signals needed to rank competitively for photography services in Zeitz.

**Immediate focus:** Fix canonical URL, implement LocalBusiness schema, improve meta tags, and ensure XML sitemap is in place.
