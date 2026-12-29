---
name: apply-guidelines
description: Check completed Keyfob 3D Generator changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] Geometry still prints in one piece: parts overlap, the underside is
      flat, and dimensions are in millimetres.
- [ ] Nothing that should stay out of the print, such as helpers or guides,
      sits inside the exported group.
- [ ] After a geometry change, both styles render in the browser and export an
      STL.
- [ ] The font still comes from `src/assets/`, not from `three`.

## Checks

Confirm that the checks relevant to the change passed: `npm run build`. There
are no tests or linter, so say what you checked in the browser.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
