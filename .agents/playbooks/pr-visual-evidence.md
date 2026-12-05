---
extends: [opening-a-pr]
when: A ticket that changes UI surface, where the PR body must carry visual proof.
---

- **After** "Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones" add: for a UI ticket, append `## Evidence` after `## Verification` and never drop it: a before/after table, native 1x screenshots at matched viewport and crop, GIF when motion matters. A UI PR body without images is incomplete, so the PR is not ready to open until they are attached. When motion matters, attach a GIF: it is the one animated format that renders in VS Code preview, GitHub markdown, and browsers. Capture frames at a matched viewport, pace with variable timing (short for fast action, a pause after each action, longest hold on the final state), and assemble with imageio, which preserves distinct frames. Reference attachments by full URL, never by repo-relative paths, and never commit screenshots to the branch only for the PR body.
