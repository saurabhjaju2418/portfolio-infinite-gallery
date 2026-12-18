# Saurabh Jaju — Infinite Gallery Portfolio

One static variant: `index.html` only, no build step, no external assets. Open it in a browser or serve the folder with any static host.

## Concept

An endless draggable wall of project/skill cards. Drag in any direction with pointer momentum; the 1280×960 tile wraps seamlessly, so the wall never ends. Alternatives for people who cannot or prefer not to drag: on-screen arrow buttons, and arrow keys (Shift = faster, Home = reset) when the wall is focused. A 3-step guided tour with a progress bar visits Beacon → VaultFind → LeetCode.

Cards: Beacon (live: https://beacon-ctm.pages.dev/), VaultFind (live: https://vaultfind.pages.dev/), 330 LeetCode Accepted, Emirates 10+ years, Java & Spring, AI Agents, MCP, CodeWithJazz, Dubai, SQL & Data, open-source builds, and a next-step card. Claims are limited to the facts supplied for this variant.

## Standing rules applied

- **i18n:** language picker — English (default), हिन्दी, العربية (RTL via `dir="rtl"`). Never auto-switches from device locale; choice persisted in `localStorage` (`portfolio-gallery-lang`).
- **Themes:** Gallery (the original/current theme, preserved as an option), Dark, System, Day. Choice persisted (`portfolio-gallery-theme`); System follows `prefers-color-scheme` live.
- **10 UX rules:** primary action always in the same place (detail panel); search label above its field; search error explains the fix; wall position, selected card and detail-panel scroll preserved across reloads; guided tour shows step + progress bar; selected/matched states use ✓ + underline/dashed outline, not colour alone; destructive “Reset view” is separated by a divider and placed apart; empty search state guides the next step with a clear action; disabled live-link and tour buttons explain why; body text capped at 65ch line length.
- **Access:** 48px minimum targets, visible focus, skip link, `aria-pressed` pickers, live-region status, `prefers-reduced-motion` disables momentum and transitions, responsive layout for small screens.

## Notes

- Search highlights matches (dashed outline + “✓ Match”) and dims the rest; it does not remove cards from the wall.
- Clicking a card selects it without triggering after a drag (movement threshold).
- Not pushed anywhere; no repository was created for this variant.
