# SEO Check Project

## Project Overview

This project automates SEO analysis and content generation for websites. It uses specialized agents to:
1. Analyze website pages and create markdown files
2. Collect user-defined keywords for each page
3. Generate optimized content for each page

## Workflow

### Step 1: URL Analysis Agent
- **Location**: `agents/seo-analyzer-agent.md`
- **Input**: A website URL
- **Process**:
  1. Crawls every page of the website
  2. Performs comprehensive SEO/SEA analysis
  3. Creates an individual markdown file for each page
- **Output**: All files saved in the `inbox/` directory

### Step 2: Keyword Collection Agent
- **Location**: `agents/keyword-collector-agent.md`
- **Input**: Files in the `inbox/` directory
- **Process**:
  1. Reads each page's markdown file from inbox
  2. Presents the page analysis to the user
  3. Asks the user to define one special keyword/phrase for that page
  4. Adds the keyword to the page's markdown file
- **Output**: Updated files in `inbox/` directory with keywords

### Step 3: Content Generation Agent
- **Location**: `agents/content-generator-agent.md`
- **Input**: Files in the `inbox/` directory with keywords
- **Process**:
  1. Reads each page's markdown file from inbox
  2. Uses the keyword to generate optimized content
  3. Creates new text content for each page
  4. Saves the generated content in the `outbox/` directory
- **Output**: Generated content files in `outbox/` directory

## Directory Structure

```
seoCheck/
├── claude.md                 # This file - project documentation
├── agents/
│   ├── seo-analyzer-agent.md  # Agent for URL analysis
│   ├── keyword-collector-agent.md  # Agent for keyword collection
│   └── content-generator-agent.md  # Agent for content generation
├── inbox/                    # Directory for page analysis files
└── outbox/                   # Directory for generated content files
```

## Usage

1. **Initialize the project**:
   ```bash
   mkdir -p agents inbox outbox
   ```

2. **Run the SEO analyzer agent** with a website URL
3. **Review and add keywords** to each page file
4. **Generate optimized content** for each page

## Agent Responsibilities

### SEO Analyzer Agent
- Uses web crawling and SEO analysis tools
- Handles authentication if needed
- Creates detailed page analyses
- Outputs clean markdown files

### Keyword Collector Agent
- Iterates through inbox files
- Presents content clearly to user
- Accepts user input
- Updates files with keywords

### Content Generator Agent
- Reads inbox files with context
- Generates SEO-optimized content
- Maintains page structure
- Creates well-formatted output files