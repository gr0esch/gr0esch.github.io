# Agent handoff: gr0esch.github.io

Everything an agent needs to continue work on this site without prior context.
Last updated: 2026-12-06.

## 1. What this is

- Personal academic profile page of **Samuel Groesch** (Research and Teaching Associate, Media & Internet Governance Division, IKMZ, University of Zurich).
- Hugo site using the **PaperMod** theme (`themes/PaperMod`) in profile mode. The design is overridden locally in `layouts/` and `assets/`.
- **Live at https://www.groes.ch.** gr0esch.github.io redirects there. `config.yml` still has `baseURL: https://gr0esch.github.io/`, so the sitemap and robots URLs use that domain.
- The site is essentially one page (the homepage) plus the imprint. `content/choc2023.md` is an old leftover page (`/choc2023/`).

## 2. Build, preview, deploy

- **Deploy:**
  - GitHub Actions (`.github/workflows/hugo.yaml`, "Deploy Hugo site to Pages") runs on every push to `main`.
  - CI pins **Hugo 0.112.7 extended**.
  - A deploy takes ~1 minute. Check it with `gh run list` and verify live with `curl https://www.groes.ch/`.
- **Local Hugo version:**
  - Do **not** use a locally installed modern Hugo. 0.165 fails with a `site.Social` error on this PaperMod version.
  - Download 0.112.7 into a temp/scratch dir instead:
    ```bash
    curl -L -o hugo.tgz https://github.com/gohugoio/hugo/releases/download/v0.112.7/hugo_extended_0.112.7_darwin-universal.tar.gz
    tar xzf hugo.tgz hugo
    ./hugo --destination <tmpdir>/site --environment production
    ```
- **Build output:** never build into the repo's `public/` folder. It is tracked, stale and not used by CI.
- **Local preview:**
  - Serve with `cd <tmpdir>/site && python3 -m http.server 8899 --bind 127.0.0.1`.
  - **Port 8765 is used by an unrelated program on the user's machine. Don't touch it.**
- **Screenshots and tests:**
  - Use Playwright for Python (Python 3.7 on this machine).
  - Pass `executable_path` = the `chrome-headless-shell` binary found under `~/Library/Caches/ms-playwright/`.
- **Pushing:** `git push` once hung on a credential prompt. Use `GIT_TERMINAL_PROMPT=0 git push origin main`.
- **Shell:** use quoted heredocs (`<<'EOF'`) for commit messages. Backticks were once evaluated by the shell.

## 3. Git conventions

- Conventional Commits, e.g. `feat(profile): …`, `fix(imprint): …`, `fix(favicon): …`.
- End every commit message with:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`
- **Commit or push only when the user explicitly asks.** They usually say "commit and push".
- Recent work goes directly to `main`. Older work used feature branches merged with `--no-ff`. These branches still exist locally and the user hasn't decided whether to delete them: `feature/profile-redesign` (also on origin), `feature/theme-toggle-uzh`, `fix/favicon-circle`, `fix/mobile-margin`, `fix/uzh-icon`.
- `.claude/` is untracked. Never commit it.
- The user also commits by themselves (e.g. `0a8d022`). Always read files before editing; don't assume they're unchanged.

## 4. User preferences (important)

- **Colours:**
  - No beige, cream or "papery" backgrounds. The user called a warm off-white "really papery ugly".
  - No purple or lilac.
  - Use pure white, black and neutral or cool greys only.
- **Text the user writes is used verbatim.** They rejected the agent's rewordings of the bio. Only fix obvious typos, and say that you did.
- **Size:** they prefer the original proportions and white space. Earlier oversized layouts were rejected.
- **Communication:** the user writes German or English. Reply in English, with technical terms in English.
- **Privacy:** they care about privacy and GDPR (self-hosted fonts, no Google services, obfuscated email, imprint kept out of search engines).

## 5. Design system (as implemented)

- **Fonts:**
  - **EB Garamond** (serif) for the name, article title, section titles, course titles and imprint heading.
  - **Hanken Grotesk** for everything else.
  - Both are self-hosted in `static/fonts/` (woff2, latin and latin-ext, OFL licence files included) and declared in `assets/css/common/fonts.css`.
  - No Google Fonts (GDPR).
- **Colours:**
  - Pure white background. Dark mode is neutral near-black `#0e0e0f`.
  - The legacy PaperMod purple variables are remapped to neutral greys in `assets/css/core/theme-vars.css`.
- **Dark mode:**
  - Follows `prefers-color-scheme` unless the visitor overrides it with the toggle.
  - The override is stored as `data-theme` on `<html>` and in localStorage key `pref-theme`.
  - The script that applies the stored choice early is in `layouts/partials/head.html`.
  - The toggle button (fixed top right, moon/sun fine-line icons) is in `layouts/partials/theme_toggle.html`, included from `footer.html`. Styles are in `assets/css/extended/theme-toggle.css`.
  - PaperMod's own toggle is disabled (`disableThemeToggle: true`).
- **Layout:**
  - 720px column, 170px round photo, 44px name, 16px text.
  - The photo shows in colour at the top and fades to greyscale while scrolling (`filter: grayscale(var(--shrink))`).
  - Photo and name shrink slightly on scroll (170→136px, 44→36px). They are **not sticky**. `--shrink` (0..1) is set by JS in `index_profile.html`.
  - Intro fade-in animation on load. `prefers-reduced-motion` is respected everywhere.
  - Mobile side gap is 28px at ≤768px and 22px at ≤380px (`assets/css/extended/mobile.css`).
- **Icons:** `layouts/partials/icon_fine.html` holds fine-line SVG icons, called as `partial "icon_fine.html" (dict "name" "<key>" "size" N "stroke" S)`. Custom ones:
  - `uzh`: the Grossmünster, extracted from the official UZH logo (https://www.cd.uzh.ch/dam/jcr:e2f01a3c-e263-427a-91d7-723fc337af4b/uzh-logo.svg) via an SVG mask. It sits inside a seal-ring circle (r=11) with a ground line.
  - `euflag`: EU flag outline with 12 stars.
  - `paperzzz`: rounded square with an italic Georgia "P" and a dot (from the Paperzzz favicon).
  - `swisscross`: used for Frag den Bund.
  - Also: waves, clock, calendar, merge, arrow, plus, close, moon, sun, camera, and the social icons.
- **Favicon:**
  - Plain black circle: `static/favicon.svg` = `<circle cx="32" cy="32" r="30" fill="#111"/>`.
  - Also `favicon.ico`, the 16/32 PNGs and `apple-touch-icon.png`.
  - The head links the `.ico` (`sizes="any"`) and the SVG.
  - Known trade-off: nearly invisible in dark tab bars.
- **Analytics:** Google Analytics is never loaded (no ID set). Umami (self-hosted) is mentioned in the privacy text.

## 6. Content and where it lives

- **Bio:**
  - Lives in `config.yml` → `params.profileMode.subtitle`. This is the user's exact wording; keep it verbatim.
  - It ends "…My research interests include platform governance, focusing on the Digital Services Act, as well as computational methods. In my free time I run or <a …samuelgroesch.de>take photos</a>."
  - `params.description` (SEO meta) still has an older bio. Updating it was offered, but the user hasn't answered.
- **Social icons:** `config.yml` → `params.socialIcons`: Email, UZH (labelled "UZH profile"), Twitter, LinkedIn, GitHub, camera (samuelgroesch.de). The labels map is in `index_profile.html`.
- **Profile sections:** `data/profile.yaml`, rendered by `layouts/partials/index_profile.html`.
  - Collapsible `<details>` sections, closed by default, with an animated close:
    No eyebrow prefixes on the section headings (removed 2026-12-06 at the user's request).
    1. Published articles: `articles` (year, venue, title, summary, authors as HTML, url). The title links to the DOI, with an underline-on-hover animation.
    2. Software & Tools: `tools`. The `kind` field (e.g. "Civic platform") is still in the YAML but is no longer rendered. 3-column cards (2 columns ≤720px, 1 column ≤480px) that invert only on hover or keyboard focus.
       - Current order: Frag den Bund, Paperzzz (paperzzz.com), EP Staff Register (ep.groes.ch), Which Badi? (welchesbadi.ch), ZRH Wait Times (zrh.groes.ch), Flight to Calendar (flighttoics.groes.ch).
       - **Book PDF Merger** is hidden with `hidden: true`.
    3. Teaching: `teaching` (level, format, title, terms). One box with a row per course and semester pill tags that stack on mobile.
       - "Visual Topic Modeling" (Fall 2024, Fall 2025)
       - "Governance of Artificial Intelligence" (Spring 2025, Spring 2026)
       - "Research Seminar and Supervision of Bachelor's Theses" (Fall 2026, Spring 2027). The user originally wrote "…Supervising Bachelor's Theses". Restoring that wording was offered, but the user hasn't answered.
- **Styles:** profile styles are in `assets/css/common/profile-mode.css`; footer and imprint styles are in `assets/css/common/footer.css`.

## 7. Imprint

- **Content:** English; the heading is "Imprint". The text is in `layouts/partials/imprint_content.html`:
  - Address: Samuel Groesch / c/o PRIGGE Recht / Sternstraße 58 / 40479 Düsseldorf / Germany. This is a c/o service address that replaced the user's private address.
    - The user was warned that a c/o address must be a genuine address where legal documents can be served.
    - The old private address still exists in git history.
  - Email samuel@groes.ch, obfuscated: built by JS from `data-u`/`data-d` (`layouts/partials/imprint_mail.html`), with the visible fallback text "samuel [at] groes.ch". There is no phone number.
  - Copyright section.
  - Privacy section: Umami, then GitHub Pages hosting, both under Art. 6(1)(f) GDPR, plus data subject rights.
- **Keeping it out of search engines** (implemented 2026-10-17, **NOT YET COMMITTED**, see §8):
  - The text exists only on `/imprint/`:
    - Defined by `content/imprint.md` with `robotsNoIndex: true` and `_build.list: never`, so it's left out of the sitemap and RSS.
    - Laid out by the standalone template `layouts/imprint/single.html`.
  - `layouts/robots.txt` overrides PaperMod's and has `Disallow: /imprint/` in production.
  - The homepage contains only an empty `<dialog>` shell (`layouts/partials/imprint.html`). Clicking the footer link "Imprint" (`/imprint/`, `rel="nofollow"`, in `layouts/partials/footer.html`) fetches `/imprint/`, injects `[data-imprint-content]` and opens the modal.
  - Fallbacks: without JS, or if the fetch fails, the link navigates to `/imprint/`.
  - Verified locally in headless Chrome: the dialog opens with the address and a working email link, reopening works, there are no JS errors, and the standalone page is fine on desktop and mobile.
- **samuelgroesch.de:** https://samuelgroesch.de/impressum/ is a separate site (the photography site). It still shows the user's old private address. The user knows; it's out of scope for this repo.

## 8. Current state and open items

- **Last pushed commit:** `45e303e` fix(imprint): use c/o PRIGGE Recht address instead of private address. It is live and verified.
- **Uncommitted (waiting for the user's "commit and push"):** the noindex/no-crawl imprint work from §7.
  - Changed: `assets/css/common/footer.css`, `layouts/partials/footer.html`, `layouts/partials/imprint.html`.
  - New: `content/imprint.md`, `layouts/imprint/single.html`, `layouts/partials/imprint_content.html`, `layouts/partials/imprint_mail.html`, `layouts/robots.txt`, and this `AGENTS.md`.
  - Suggested message: `feat(imprint): keep imprint out of search engines`.
  - Also uncommitted: tool cards no longer show the `kind` label, and section headings no longer have the Research/Building/University prefixes (`layouts/partials/index_profile.html`, `assets/css/common/profile-mode.css`). Suggested message: `refactor(profile): drop tool kind labels and section prefixes`.
  - After pushing, verify on the live site:
    - https://www.groes.ch/robots.txt shows `Disallow: /imprint/`.
    - The homepage HTML no longer contains "PRIGGE".
    - The dialog still opens.
- **Offered but not answered by the user:**
  - delete the merged feature branches
  - update the SEO `params.description` to the new bio
  - restore the original Teaching wording "Supervising Bachelor's Theses"
- **Design canvas:** https://claude.ai/artifact/Q3GAZsappsdSwZaufAU3nC (design exploration rounds 1–7; the final choice was "Round 7 — D, white, original scale"). Historical reference only.

## 9. Commit history of the redesign (newest first)

| Commit | Change |
|---|---|
| `45e303e` | imprint uses the c/o PRIGGE Recht address |
| `0a8d022` | (by the user) add Frag den Bund, hide Book PDF Merger |
| `4c534ae` | Teaching section below Software & Tools |
| `9fbbd69` | Paperzzz card links to paperzzz.com |
| `2070d40` | EP Staff Register, Paperzzz icon, reorder tools |
| `6e88e3c` | article title is a link |
| `5144b96` | UZH seal ring + ground line |
| `dd08008` | Grossmünster icon + plain black favicon |
| `9cef5fa` / `bbb92c7` | self-drawn UZH building (superseded) |
| `954ef68` / `ddd34d3` | theme toggle, UZH text icon, English imprint, SVG favicon |
| `4561c08` / `c8eb8a4` | black circle favicon, free-time bio line |
| `b2b8f58` / `caabfde` | mobile margin, colour photo, bio |
| `3701e5f` / `429c2a5` / `0c7d0f6` | initial redesign + SG favicon |
