---
name: update-github-info
description: Propose practical, source-cited updates to Mona's GitHub Info page.
intent: Keep Mona's GitHub Info page current with concise, practical updates from official GitHub news.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
tools:
  edit: 
  web-fetch: 
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    draft: false
    allowed-files:
      - "site/content/github-info.md"
    max-patch-files: 1
engine:
  id: copilot
  copilot-sdk: true
---

# Update GitHub Info

Keep Mona's GitHub Info page useful, current, and easy for developers to scan.

1. Read `notes/mona-notes.md` and `site/content/github-info.md` before making any changes.
2. Use the web-fetch tool to read https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/.
3. Select only recent, concrete updates or useful Copilot workflows that are relevant to the page's existing themes and help developers use GitHub. Verify every new factual claim against its source and link each item directly to its GitHub Blog, Changelog, or Awesome Copilot workflow page.
4. Keep summaries short and practical. Preserve the page's editorial angle and existing useful content. Maintain a concise “Recent GitHub updates” section with no more than three useful items; avoid duplicating updates already represented on the page.
5. If any required source cannot be read, or there is no relevant, non-duplicate update worth publishing, make no changes and use `noop` with a brief reason.
6. When the page changes, open one pull request for Mona to review. Summarize the practical updates and cite their sources in the pull request description. Do not write directly to the default branch or modify any other file.
