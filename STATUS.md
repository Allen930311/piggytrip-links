# PiggyTrip Links — Status

> Last reviewed: 2026-12-05. Since 2026-11-14, 12 `chore(img)` commits added post images (2026-11-18 to 2026-12-01), and one `chore` commit (71f9699, 2026-11-19) removed an unused Trip.com screenshot. No change to `index.html` or affiliate links; deployment boundary unchanged.

## Lifecycle

**ACTIVE deployment surface.**

This repository is the static GitHub Pages / link-page boundary for PiggyTrip.
It is **not** independent Affiliate/Travel product truth.

## Authority split

`Allen930311/affiliate-marketing` owns:
- Travel / PiggyTrip product intent;
- affiliate-link truth;
- commercial/content decisions;
- page-generation source when applicable;
- publication authorization.

This repository owns:
- the static deployed copy (`index.html`);
- GitHub Pages delivery boundary;
- deployment-specific assets/configuration.

Never infer current affiliate commercial truth merely from links already
present in `index.html`.

## Known items

- `index.html` still has three Trip.com flight links (Tokyo, Seoul, Bangkok).
  These are the current deployed copy, not verified commercial truth.
- Recent posts promote routes that are not on the page (for example Okinawa).
  The route list should be aligned only when Affiliate Marketing supplies
  official Link Builder links. Allen agreed on 2026-12-05 to align it in passing
  at that point.
- Post images accumulate in git history here. Each `chore(img)` commit adds
  files that stay in the repository history even after they are unused.

## Current next action

No independent feature roadmap is authorized here.

Update the static deployment only when the owning Affiliate Marketing workflow
or Allen supplies/authorizes a concrete deployment change. Otherwise keep the
surface stable.

## Remote/local boundary

Remote `main` is shared deployment truth. A local generated page or unpushed
link change is not published/shared truth.
