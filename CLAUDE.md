# IG-Posts: Claude Code brief

Scheduled Facebook and Instagram poster. `.github/workflows/post.yml` runs daily at 16:00 UTC and calls `bcc-ig-autopost/publish.py`, which publishes only the entry in `bcc-ig-autopost/posts.json` dated today (Pacific). No entry for today means nothing posts.

- Adding or dating an entry in `posts.json` on `main` schedules a real public post. Ask Matt before doing it.
- The Meta token is the repo secret `MACKO`. Never print, copy or commit it. Use the workflow's `check_only` input to test the token without posting.
- `images/`, `lost-trail/` and `thelma/` hold photos. Sources and rights notes: `PHOTO_SOURCES.md`.
- The Backcountry Chalet belongs to Quit Your Day Job LLC (rules in `macko64x/qydj-ops`). Lost Trail and Thelma rules live in `macko64x/Macko`.
- Never assume: ask with concrete options when an instruction is vague.
