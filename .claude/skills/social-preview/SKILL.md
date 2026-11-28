---
name: social-preview
description: >-
  Use when making or changing a repository's social preview — the 1280×640 image GitHub sends
  when a link to the repo is shared in a chat or on social media. Covers waiting until the app's
  style is settled, writing it for players rather than developers (no stack, server, language or
  hosting details), building it from the app's real screenshots, rendering it from an HTML
  template in the existing screenshot generator so it is reproducible, gating it like the other
  generated images, checking any count it claims against the code, and uploading it by hand.
---

# Social preview

The image is seen by someone deciding whether to click a link a friend shared. That person wants
to know what the thing *is* and whether it is for them — not how it is built.

## When

Only once the app's look has settled: the preview is made from screenshots and the app's own
colours and fonts, so a restyle makes it stale. It is a finishing touch, not a first step.

## What goes on it — written for players

- **The name**, big, in the app's own title font and colours.
- **One line saying what it is**, in plain words: "The classic pawn-and-card game, played online
  with friends." Not "A Spring Boot + Angular implementation of …".
- **At most three short tags** with facts a player decides on: player count ("2–8 players"),
  team play, the number of variants, "Phone & desktop", other names the game goes by.
- **The game itself**: real screenshots of the board or sheet, not mock-ups.

Leave out what players are not interested in:

- the language, framework or libraries (Angular, Spring Boot, Java, TypeScript …)
- the server, the hosting or the hardware (Raspberry Pi, Tomcat, Docker, "self-hosted")
- CI, test, coverage or licence badges, and architecture of any kind

If a fact only matters to someone reading the code, it belongs in the README, not here.

Use your own art. Never the publisher's box art or logo of the board game it is based on.

## How it is made — generated, never edited by hand

- **An HTML template in the repo**, next to the PNG it produces. It references the screenshots the
  generator already takes, so the preview always shows the current app.
- **Rendered by the existing screenshot generator** (Playwright, Selenium …), right after the
  screenshots it uses. Screenshot a fixed 1280×640 element, not the window, so the size is exact.
  Wait for `document.fonts.ready` and load web fonts with `display=block`, or the title is
  sometimes captured in the fallback font.
- **Reproducible**: run the generator twice and check that the PNG is byte-identical. Only then
  can it be gated.
- **Gated with the other generated images**: add the PNG to the regenerate-and-`git status` check
  in the pre-push hook or the deploy script, so a stale preview blocks the push or deploy.
- **Counts it claims are checked against the code.** A tag like "15 sheet variants" is typed by
  hand and goes stale silently. Give it an id, have the generator compare its text with the real
  count before it screenshots, and fail with a message that says which file to update. Prove the
  check goes red by putting in a wrong number once.

## Layout

- 1280×640. Keep text and faces at least 40px from the edges: some sites crop the image.
- It is mostly seen small, around 400px wide. Title about 100px or larger, the line under it
  about 28px, tags about 18px. Check the PNG scaled down, not only full size.
- A dark background reads well on both light and dark chat themes.

## Uploading

There is no API for it. Upload the PNG by hand: **Settings → General → Social preview**.

- It shows only in link previews on other sites (Slack, Discord, WhatsApp, X, LinkedIn …), not in
  GitHub's own lists of repositories.
- A private repo's preview cannot be fetched from outside, so it shows nothing there.
- Sites cache previews; after uploading a new one, an old link may show the old image for a while.
