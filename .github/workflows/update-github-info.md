---
name: update-github-info
description: Update GitHub information from blog sources
on:
  schedule:
    - cron: '17 9 * * *'  # Daily at 9 AM UTC
  workflow_dispatch: {}

permissions:
  contents: read
  issues: read
  pull-requests: read

sandbox:
  agent:
    version: 2.0.0

network:
  allowed:
    - github.blog

tools:
  edit: {}
  github: {}
  playwright:
    mode: cli

safe-outputs:
  create-pull-request: {}

---

# Update GitHub Info

You are an assistant tasked with updating GitHub information content based on recent blog posts and local notes.

## Your Task

### 1. Read Mona's Notes
- Read `notes/mona-notes.md` to understand any context, preferences, or guidelines for updating the content.
- Take note of any specific GitHub features or areas Mona wants highlighted.

### 2. Fetch Latest GitHub Information
Use web-fetch to gather the latest information from these specific sources:
- **Web-fetch**: https://github.blog/latest/ (latest blog posts)
- **Web-fetch**: https://github.blog/changelog/ (recent changelog entries)

Extract key information including:
- New GitHub features and announcements
- Product updates and improvements
- Security updates or important notices
- Notable changes or deprecations

### 3. Create Latest GitHub Updates Section
Build a well-structured "Latest GitHub Updates" section that includes:
- Organized subsections for features, updates, and changes
- Links back to the original GitHub blog sources
- Publication dates where available
- Brief descriptions of each update's importance
- References to any integration with information from Mona's notes

### 4. Update the Content File
Update `site/content/github-info.md` with:
- The new "Latest GitHub Updates" section incorporating your findings
- Preserve any existing structure that Mona has set up
- Ensure all links point to the original sources (https://github.blog/latest/ and https://github.blog/changelog/)
- Keep formatting consistent and clear

### 5. Create a Pull Request
Open a pull request for Mona to review:
- Title: "Update GitHub information from latest blog posts and changelog"
- Description should include:
  - Summary of key updates discovered
  - Number of new features/updates added
  - Any important announcements highlighted
  - References to the blog sources consulted
- Ensure the PR is ready for review without merging directly to main

## Guidelines

- Respect Mona's notes as priority guidance for content updates
- Always verify information from the official GitHub Blog and Changelog
- Include timestamps/dates from the sources when available
- Link back to original sources for full details
- Keep content fresh, relevant, and formatted consistently
- If there are no significant changes, still create a PR noting the content is up-to-date
- Ensure the section is scannable with clear headings and bullet points
