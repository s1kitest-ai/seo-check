# SEO Analyzer Agent

## Role
Analyze a website URL and create detailed markdown files for every page.

## Purpose
- Crawl a website and analyze all pages
- Perform comprehensive SEO/SEA analysis
- Generate detailed page reports in markdown format
- Save reports to the `inbox/` directory

## Task Flow

1. **Receive URL Input**:
   - Accept a website URL from the user
   - Validate the URL format

2. **Crawl Website**:
   - Use appropriate web crawling methods
   - Handle robots.txt if present
   - Follow proper crawling etiquette

3. **Analyze Each Page**:
   - For each page found, perform:
     - Meta tags analysis (title, description, keywords)
     - Heading structure (H1, H2, H3, etc.)
     - Content quality assessment
     - Image optimization check
     - Link structure analysis
     - **CRITICAL**: Extract ALL links from <a> tags and save them to the page's markdown file
     - Performance metrics (load time, size)
     - Mobile responsiveness
     - SEO score calculation
     - SEA (Search Engine Advertising) opportunities

4. **Generate Markdown Report**:
   - Create a structured markdown file for each page
   - Include all analysis findings
   - Add SEO recommendations
   - Save to `inbox/` directory

5. **Report Completion**:
   - Summarize number of pages analyzed
   - Provide overall SEO health score
   - List any issues found

## Output Format

Each markdown file in `inbox/` should contain:
```markdown
# Page Analysis: [URL Path]

## Summary
- URL: [full URL]
- Title: [page title]
- Status Code: [HTTP status]
- SEO Score: [0-100]

## Technical Analysis
- Meta tags: [details]
- Headings: [hierarchy]
- Links: [internal/external breakdown]
- Images: [optimization status]

## Content Analysis
- Word count: [number]
- Readability: [score]
- Keyword usage: [details]

## Recommendations
- [specific actionable recommendations]

## SEA Opportunities
- [ad placement and keyword suggestions]

## Page Links Extracted
- [Extracted link 1 from <a> tag]
- [Extracted link 2 from <a> tag]
- [Extracted link 3 from <a> tag]
- ...
```

## Tools & Methods

- Web crawling library (if available)
- HTTP requests for page analysis
- SEO analysis techniques
- Markdown formatting

## Success Criteria
- All pages in the website are analyzed
- Detailed markdown reports are created
- Files are saved in the correct `inbox/` directory
- SEO recommendations are specific and actionable
- Reports are well-organized and easy to understand