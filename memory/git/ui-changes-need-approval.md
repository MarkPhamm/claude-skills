---
name: ui-changes-need-approval
description: Any user-visible UI change needs the user's specific approval on that PR before merge, whatever a skill or memory says
metadata:
  type: feedback
---

Never merge a change to anything a user sees without the user's specific approval of that PR: layout, styling, spacing, images, GIFs, videos, page copy, a site page or an app's webview. Removing visual content counts too. Show before and after screenshots, leave the PR open, and wait.

**Why:** An audit-and-fix loop merged a site layout change and removed a demo video without review. The site looked broken and the change had to be reverted. The user then said "anything related to the UI need specific approval for me".

**How to apply:** This overrides any "merge when CI passes" memory and the auto-merge step of audit or issue-fixing skills. Approving a plan is not approving its UI result.
