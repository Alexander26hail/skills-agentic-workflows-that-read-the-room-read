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
    - github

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

1. **Read the local notes**: Read `notes/mona-notes.md` to understand any context or preferences for updating the content.

2. **Fetch latest GitHub blog information**:
   - Fetch the latest GitHub blog posts from https://github.blog/latest/
   - Fetch the GitHub changelog from https://github.blog/changelog/

3. **Update the content file**: Based on the information gathered, update `site/content/github-info.md` with:
   - Latest GitHub features and announcements
   - Recent changelog entries
   - Key GitHub product updates
   - Format the content clearly with sections and links to the original sources

4. **Create a pull request**: Open a pull request with your changes for Mona to review:
   - Use a descriptive title like "Update GitHub information from latest blog posts"
   - In the PR description, summarize the key updates you've made
   - Reference any important features or changes discovered
   - Ensure the PR is ready for review but does not merge directly to main

## Guidelines

- Preserve any existing structure in `site/content/github-info.md` that Mona has set up
- Link back to the original GitHub blog posts where applicable
- Keep the content fresh and relevant to GitHub users
- If there are no significant changes, you can still create a PR noting the content is up-to-date
