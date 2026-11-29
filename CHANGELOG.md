# Changelog

## 1.3.1 - 2026-11-29
- Fix: jumping to the end of an ad could leave the player black (some ads are stitched into the video). Ads now play
  muted at 16x until Skip shows up instead.

## 1.3.0 - 2026-11-29
- Stop tripping YouTube's ad-block check: watch-page ad slots (player ads, companions, overlays) are no longer
  hidden, since that's what the check looks for. Feed, search and masthead ads still go.
- Video ads now get muted and fast-forwarded to the end, and Skip is clicked the moment it appears.
- If the "ad blockers aren't allowed" box shows up anyway, it's closed and the video keeps playing.

## 1.2.0 - 2026-11-21
- Hide ad blocks too: in-feed and search ads, the home masthead ad, sponsored watch-page cards, companion, overlay
  and promo banners, the ads panel (desktop and mobile). Video ads themselves still play.

## 1.1.0 - 2026-11-21
- Hide the **Shorts** filter chip on search and shelves titled "Shorts" (new sweeper for elements CSS can't select)
- Hide the Shorts entry in the collapsed (mini) sidebar
- Fix: the page observer could fail to attach at `document-start` before `<html>` existed, which left some Shorts
  visible after in-app navigation

## 1.0.0 - 2026-11-21
- Initial release: hide Shorts across YouTube; `bruh stop scrolling` on Shorts pages
