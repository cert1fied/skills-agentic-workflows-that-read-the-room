---
name: update-github-info
description: Keep the GitHub Info page current with practical updates from the GitHub Blog and Changelog.
intent: Keep site/content/github-info.md concise, useful, and backed by current official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "GitHub Info: "
    reviewers: [mona]
    draft: true
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` before making changes.
Then use web-fetch to read all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Choose only recent, verified updates that help developers learn GitHub faster
and fit the existing page. Keep summaries short and practical, avoid duplicating
existing content, and cite the exact source link for each addition. Sources may
be GitHub Blog, Changelog, or Awesome Copilot workflows. Preserve the page's
existing structure and editorial angle.

Edit only `site/content/github-info.md`. If none of the sources has a useful new
update, leave the file unchanged and call `noop` with a brief reason. If a
required file or source cannot be read, do not guess or fabricate details; use
`report_incomplete` instead.

When there is a meaningful change, open one draft pull request containing only
the page update and request review from Mona (`mona`). Summarize the changes and
include the source links in the pull request description. Do not write directly
to the default branch.
