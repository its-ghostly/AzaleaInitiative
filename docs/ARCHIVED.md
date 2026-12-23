# Archived features

Everything we've hidden or switched off on the site, plus how to bring it back. Where possible, the code and copy are still in the repo, so reviving something is a small change rather than a rebuild.

After reviving anything, run `npx tsc -b`, check the page locally (`npm run client`, then http://localhost:5173), and then deploy. Pushing to `main` alone does **not** update the live site; the built `dist/` also has to be pushed to the `gh-pages` branch.

---

## Archived (code kept, switched off)

### Fundraising bulletin board (home page)

The pinned "bulletin board" card for the Winter Service Intensive with 香園, which had a $10,000 planned campaign goal.

- **Where:** the `current-mission-section` in `src/App.tsx`, between `guidelines-section` and `donation-section` (`#donate`). It only shows on the home page.
- **Copy:** the `fund.*` keys in `src/i18n/translations.ts` (EN / 繁中 / 简中).
- **Styles:** `.current-mission-section`, `.bulletin-board`, `.mission-note`, `.mission-postcard`, `.fund-card`, `.fund-top`, `.fund-goal` and `.fund-status-note` in `src/App.css`.
- **To revive:** set `SHOW_FUNDRAISING_BOARD = true` near the top of `src/App.tsx`.
- **Before reviving:** the copy is out of date. It says "Fundraising is not open yet", but donations are now live on Zeffy (`DONATION_URL`). Update `fund.statusTitle`, `fund.statusBody` and `fund.body`, decide whether the $10,000 goal still applies, and consider adding a Donate button that links to `DONATION_URL`.

### Updates tab

The "Updates" page (`?page=updates`).

- **Where:** the updates section and its copy are still in `src/App.tsx`, and the `nav.updates` / `updates.*` keys are still in the translations. The page is just no longer routable or linked.
- **To revive:**
  1. In `resolvePage()` in `src/App.tsx`, add `|| requested === 'updates'` back to the list of accepted pages, and delete the "Updates tab is archived" comment above it.
  2. Add the nav link back in the header `<nav>` (for example after the Contact link):
     ```tsx
     <a href="?page=updates" aria-current={page === 'updates' ? 'page' : undefined}>{t('nav.updates')}</a>
     ```

### Winter Service Intensive interest applications

The applications are closed, and the site says they reopen next winter. Closing them hid the Apply buttons, replaced "How to apply" with a closed notice, and removed the Apply call-to-action from the winter event.

- **Where:** the `WINTER_APPLICATIONS_OPEN` flag in `src/App.tsx`. The closed-state copy is in the `winter.closedTitle`, `winter.closedBody`, `winter.selectivityClosed` and `winter.ctaJournalClosed` keys.
- **To revive:** set `WINTER_APPLICATIONS_OPEN = true`.
- **Before reviving:** update the season dates and the deadline in the `winter.*` copy. Also make sure `WINTER_INTEREST_FORM_URL` points to an open Google Form for the new season (see `docs/WINTER_INTEREST_FORM.md`).

---

## Hidden until launch

### Header "Sign in" (community account)

- **Where:** the `src/components/CommunityAccount.tsx` component still exists. It was removed from the header in commit `8809c88` ("Hide the header Sign in control until the art platform is ready").
- **To revive:** re-import it in `src/App.tsx` (`import CommunityAccount from './components/CommunityAccount'`) and put `<CommunityAccount />` back in `.header-right`, between `<LanguageSwitch />` and the menu button.

### Hsiang Yuan history and founder interview (own page)

A "Hsiang Yuan's History" page (`?page=history`) with the founder's photo, a short history of 香園, and an interview excerpt, to build credibility for the winter program. People reach it from a "Learn more about Hsiang Yuan's History" button in the winter hero and a footer link. It is built but switched off until the real content is ready, so neither the button nor the page shows on the live site.

- **Where:** the `hy-section` in `src/App.tsx`, the hero button next to "Explore the winter program", and the footer link. All three are switched on and off by `SHOW_HY_FOUNDER`. While it is off, `?page=history` opens the home page.
- **Copy:** the `hy.*` keys in `src/i18n/translations.ts` (EN / 繁中 / 简中). Right now they are placeholders ("Coming soon").
- **To launch:** put the founder's photo in `public/` and set `HY_FOUNDER_PHOTO` (for example `'brand/hy-founder.jpg'`), write the real history and interview answers in the `hy.*` keys, get Hsiang Yuan's permission for the photo and quotes, then set `SHOW_HY_FOUNDER = true`. Add more questions by copying the `hy.q1` / `hy.a1` pattern.

### Art platform pages (draw / thank-you notes / gallery)

- **Where:** `?page=draw`, `?page=thank` and `?page=view` currently render `ComingSoonPanel` in place of the real tools. `src/components/DrawingStudio.tsx` is still in the repo. Design notes are in `docs/DRAWING_STUDIO_DESIGN.md` and `docs/COMMUNITY_PLATFORM_DESIGN.md`.
- **To revive:** swap the `<ComingSoonPanel />` in each section back to the real component.

---

## Removed (not archived)

These were deleted rather than switched off, so reviving them means getting them back from git history or rebuilding them.

- **About tab:** removed from the header. Its "What we believe" section (`.statement`, `#mission`) now lives on the home page, after the Winter Service Intensive. The old `?page=about` link now opens the home page, and the footer's "Our mission" link jumps to `#mission`. The "Connect through art" note (`.quiet-art-section`) that sat under it is still in `src/App.tsx` but hidden on every page. The `nav.about` keys are still in the translations. To bring the tab back, re-add `'about'` to `SitePage` and `resolvePage()`, add the nav link, and restore the `.page-about` rules in `src/App.css` (see git history before this change).
- **Home nav button:** removed because the logo already links home. To bring it back, see the header `<nav>` in commit `14e64c2` or earlier.
- **Board openings recruitment (banner, page, and application questions):** removed at your request before it was ever committed, so it is **not** in git history. The drafts only exist in our earlier Grok Build chat. The general recruitment form it was adapted from is in `docs/GENERAL_RECRUITMENT_FORM.md`.
