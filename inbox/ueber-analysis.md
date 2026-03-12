# SEO Analysis: Über uns (About Page)

**Analyzed URL:** https://www.foto-kreil.de/ueber.html
**Analysis Date:** 2026-03-12
**Page Type:** About / Team Page

---

## Executive Summary

The "Über uns" page introduces the photographer behind Foto Kreil. It contains a brief bio and a professional portrait photo. The page provides the human element that builds trust with potential clients.

**Overall SEO Score: 55/100**

---

## 1. Technical SEO Analysis

### 1.1 Page Information
- **File Size:** 5.0 KB (132 lines)
- **Template:** Same as homepage (consistent design)
- **Active Menu Item:** "Über uns" marked as active in navigation

### 1.2 HTML Validation
- ✓ HTML5 DOCTYPE
- ✓ Language: de-DE
- ✓ Viewport meta tag
- ✓ Bootstrap framework

### 1.3 Canonical URL
- **Current:** `http://0.0.0.0:4000/ueber` (development URL - **CRITICAL ISSUE**)
- Should be: `https://www.foto-kreil.de/ueber.html`

---

## 2. Meta Tags Analysis

### 2.1 Title Tag
- **Current:** `Über uns | Foto Kreil – Das Fotoatelier am Zeitzer Rathaus.`
- **Length:** ~82 characters
- ✓ Appropriate length
- ✓ Brand included at end
- ✓ Uses pipe separator
- **Recommendation:** Consider: `Über uns | Ihre Fotografin in Zeitz | Foto Kreil`

### 2.2 Meta Description
- **Current:** `Foto Kreil – Das Fotoatelier am Zeitzer Rathaus.`
- **Length:** 56 characters (too short)
- **Issues:** Same generic description as homepage
- **Recommendation:** Bio-focused description including photographer's name, experience, and unique value proposition

### 2.3 Open Graph Tags
- og:title: "Über uns" ✓
- og:description: Generic, not page-specific ✗
- og:url: development URL ✗
- og:site_name: ✓
- og:type: website ✓

### 2.4 Twitter Cards
- twitter:card: summary ✓
- twitter:title: "Über uns" ✓
- **Missing:** twitter:description, twitter:image

---

## 3. Header Structure

### H1 Tag
- **Content:** `Über uns`
- ✓ Single H1 present
- ✓ Descriptive
- ✓ Matches page purpose

### H2-H6 Tags
- No secondary headings in content
- **Recommendation:** Add H2 for different bio sections:
  - Meine Philosophie
  - Erfahrung & Ausbildung
  - Arbeitsweise

---

## 4. Content Analysis

### 4.1 Page Content
**Current Text:**
> "Ich bin Fotografin aus Leidenschaft und das nicht erst seit heute. Vor langer Zeit habe meine Liebe zur Fotografie zum Beruf gemacht und eine professionelle Ausbildung in einem Leipziger Atelier absolviert. Seit dem ist die Kamera mein 'zweites Ich'. Ich mag es einfach mit unterschiedlichen Menschen zu arbeiten und dabei der Kreativität freien Lauf zu lassen."

**Translation:**
"I am a photographer by passion and not just since today. A long time ago I turned my love for photography into a profession and completed a professional apprenticeship in a Leipzig studio. Since then the camera is my 'second self'. I simply enjoy working with different people and letting my creativity run free."

### 4.2 Content Evaluation

**Word Count:** ~40 words (very light)

**Strengths:**
- Personal, authentic tone
- Mentions Leipzig training (local connection)
- Conveys passion and experience
- Includes professional portrait image

**Weaknesses:**
- Extremely brief - only 3 sentences
- Lacks depth about services
- No specific credentials or years of experience
- No client testimonials
- No mention of equipment or style
- Missing awards, certifications, or associations
- No call-to-action

### 4.3 Keywords Present
- "Fotografin" (female photographer)
- "Leipzig" (geographic)
- "Ausbildung" (training)
- "Kreativität" (creativity)
- **Missing:** "Fotograf Zeitz", "Portraitfotograf", local keywords

---

## 5. Image Analysis

### 5.1 Main Image
- **File:** `/assets/img/kerstin.jpg`
- **Alt Text:** Not visible in HTML (img tag has no alt attribute listed)
  ```html
  <img src="/assets/img/kerstin.jpg.pagespeed.ce.uUM3wT_nfM.jpg" class="img-responsive"/>
  ```
- **Issue:** Missing alt text or alt="" - **CRITICAL ACCESSIBILITY ISSUE**
- **Recommendation:** Add descriptive alt: `alt="Kerstin Kreil, Fotografin bei Foto Kreil in Zeitz"`

### 5.2 Image Optimization
- PageSpeed optimized (pagespeed.ce.* suffix)
- Responsive class applied
- **Recommendation:** Add WebP format support

---

## 6. Schema & Structured Data

No page-specific schema markup. Only inherits base WebSite schema.

**Recommended Schema:**
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Kerstin Kreil / Dr. Elke Starke-Kreil",
  "jobTitle": "Fotografin",
  "worksFor": {
    "@type": "LocalBusiness",
    "name": "Foto Kreil"
  },
  "alumni": "Leipziger Atelier",
  "knowsAbout": ["Portraitfotografie", "Hochzeitsfotografie", "Babyfotografie"],
  "image": "/assets/img/kerstin.jpg",
  "sameAs": [] // Add social media profiles if available
}
```

---

## 7. Trust Signals Missing

Important for service-based business:
- ✗ No testimonials
- ✗ No client logos
- ✗ No professional certifications
- ✗ No awards or recognition
- ✗ No professional association memberships
- ✗ No before/after portfolio examples
- ✗ No statistics (e.g., "500+ weddings photographed")

---

## 8. Content Enhancement Recommendations

### 8.1 Expand Bio Sections
Add the following content sections:

1. **Mein Werdegang** (My Background)
   - Years of experience
   - Specific training details
   - Specializations developed over time

2. **Meine Fotografie-Philosophie** (My Photography Philosophy)
   - Approach to portrait photography
   - How sessions are conducted
   - Client experience focus

3. **Auszeichnungen & Zertifizierungen** (Awards & Certifications)
   - Professional credentials
   - Competition results
   - Continuing education

4. **Mein Equipment** (My Equipment)
   - Camera brands (Canon/Nikon/Sony)
   - Lighting equipment
   - Why this equipment matters to clients

5. **Typischer Ablauf** (Typical Process)
   - Consultation
   - Shoot day
   - Delivery timeline
   - What clients can expect

### 8.2 Social Proof Elements
- Client testimonials with photos
- Case studies of shoots
- Wedding gallery highlights
- Repeat client rates

### 8.3 Call-to-Action
- "Vereinbaren Sie jetzt einen Termin" (Book now)
- Link to contact page
- Phone number visible
- WhatsApp/email CTA

---

## 9. Local SEO Opportunities

### 9.1 Geographic Mentions
- Currently mentions "Leipziger Atelier" - good
- **Add more Zeitz/Zeitz area references:**
  - Serving Zeitz and surrounding areas (Borna, Weißenfels, Altenburg)
  - Local landmarks (Zeitzer Rathaus already in branding)
  - Community involvement

### 9.2 Google My Business
- Ensure profile is claimed and complete
- Use this page to support GMB "From the business" section
- Add team photo to GMB

---

## 10. Comparison with Competitors

Typical photography about pages include:
- Multiple team members (if studio >1 person)
- Detailed personal stories
- Personal family photos (humanizes business)
- Video introduction
- Behind-the-scenes content
- Philosophy/mission statement
- Press features
- Professional awards

---

## 11. Mobile & Accessibility Assessment

**Mobile:** ✓ Responsive layout maintained
**Accessibility Issues:**
1. ✗ Missing alt text on profile photo
2. ✗ No skip navigation link (noted on all pages)
3. ✗ Contrast assessment needed
4. ✗ Heading structure limited (only H1)

---

## 12. SEO Quick Wins

### Easy Fixes (High Impact, Low Effort)
1. ✅ Add alt text to kerstin.jpg image
2. ✅ Write unique meta description (150 chars)
3. ✅ Fix canonical URL
4. ✅ Add Person schema markup
5. ✅ Expand bio to 200-300 words
6. ✅ Add 2-3 testimonials
7. ✅ Include phone/email in visible area
8. ✅ Add service keywords to content

### Medium Effort
1. Create video introduction
2. Add "Meet the Team" section if more staff exist
3. Upload additional team/workspace photos
4. Add "As featured in" section if applicable

---

## 13. Suggested Content Structure

```
# Über uns / Ihr Fotograf in Zeitz

## Meine Leidenschaft für Fotografie
[Current 3-sentence intro, expanded]

## Ausbildung & Erfahrung
- Professional Ausbildung in Leipzig
- Years in business (X years)
- Specializations developed

## Warum Foto Kreil?
- Unique approach bullet points
- Equipment quality
- Customer service philosophy

## Mein Versprechen an Sie
- Quality guarantees
- Satisfaction commitments
- Turnaround times

## Referenzen & Auszeichnungen
[If applicable]

## Lernen Sie mich kennen
[Portrait photo with caption]

## Kontaktieren Sie mich
[Call to action with contact info]
```

---

## 14. Target Keywords for This Page

Primary:
- "Fotograf Zeitz"
- "Fotografin Zeitz"
- "Portraitfotograf Zeitz"
- "Fotoatelier Zeitz"

Secondary:
- "Fotostudio Zeitz"
- "Fotograf für Hochzeiten Zeitz"
- "Babyfotograf Zeitz"
- "Professionelle Fotografie Zeitz"

---

## 15. Final Checklist

- [ ] Fix canonical URL
- [ ] Write unique meta description
- [ ] Add alt text to profile image
- [ ] Expand content to 200+ words
- [ ] Add 2-3 testimonials
- [ ] Implement Person schema markup
- [ ] Add visible contact information
- [ ] Include target keywords naturally
- [ ] Add internal links to service pages
- [ ] Verify image displays correctly on mobile
- [ ] Check page loads <3 seconds
- [ ] Add social media links if available
- [ ] Ensure address/phone match GMB listing
- [ ] Add/update Google My Business photos

---

## 14. Target Keywords for This Page

**Primary:**
- "Fotograf Zeitz"
- "Fotografin Zeitz"
- "Portraitfotograf Zeitz"
- "Fotoatelier Zeitz"

**Secondary:**
- "Fotostudio Zeitz"
- "Fotograf für Hochzeiten Zeitz"
- "Babyfotograf Zeitz"
- "Professionelle Fotografie Zeitz"

---

## Conclusion

The Über uns page is severely underdeveloped and represents a missed opportunity to build trust and personalize the brand. With minimal investment in content development and optimization, this page could significantly improve conversion rates and support local SEO efforts. The immediate priority is alt text on the main image and content expansion with personal details, credentials, and testimonials.
