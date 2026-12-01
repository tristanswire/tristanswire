# tristanswire.com

Personal hub site for Tristan Swire: husband, dad of 3, co-founder of Aledo Run Club, building Mesa (recipe app) and Swire Studio (web dev). The site's main job is newsletter signups.

## Stack
- Plain static site: hand-written HTML and CSS. No framework, no package.json, no build step, no linter.
- Deployed on Vercel. Every merge to `main` triggers a production deploy and goes live. `vercel.json` only sets `cleanUrls` and `trailingSlash`.
- Homepage: `index.html`, styled by the `body.bio` section of `styles.css`.
- Other pages: `store.html`, `wallpaper-pack-vol-1.html`, `download/wallpaper-pack-vol1.html`. The homepage doesn't link to them. The favicon and manifest tags in `<head>` must stay identical on all four pages. Title, description, Open Graph and Twitter tags are per page. The download page has only a title and a `noindex` robots tag.
- `script.js` renders the product grid and filters on `store.html`. The two wallpaper pages also load it but it does nothing there. The homepage doesn't load it.
- Newsletter form is a cross-origin Beehiiv iframe. Its colors and fields are set in Beehiiv, not in this repo. Never try to restyle it with CSS.

## Brand rules
- Palette (CSS variables in the `body.bio` block of `styles.css`, used by the homepage; the legacy pages use the `:root` set, where `--accent` is blue #2563EB):
  - `--paper` #FFFFFF, `--ink` #111111, `--ink-soft` #4A4A4A, `--ink-faint` #6E6E6E, `--rule` #E5E5E5, `--accent` #C8F031 (volt)
- Volt is background only, always behind #111111 text. Never use volt as text, border or underline color on white (1.32:1 contrast).
- Every text and background pair must pass WCAG AA (4.5:1). Report ratios when colors change.
- No em dashes or "--" anywhere: copy, alt text, meta tags, code comments.
- Voice: plain, direct, short sentences. No hype words. Sentence case for headings.
- Don't add new colors, fonts, sections or design elements unless asked.

## Workflow
1. Always branch off an up-to-date `main`. Name branches `claude/<short-description>`.
2. Make the smallest change that does the job. Don't touch unrelated code.
3. Check your work before reporting:
   - Serve locally and check at 375px and 1280px: no horizontal overflow, no console errors.
   - Check hover and keyboard focus on anything interactive you changed.
   - No duplicate ids. Links that open new tabs use `rel="noopener noreferrer"`.
   - Search for em dashes and leftover placeholders like `[BRACKETS]`.
4. Before merging, have a separate subagent review the diff against these rules with fresh eyes. Fix what it finds.
5. Open a PR into main, squash merge with a clear one-line message, and confirm the Vercel production deploy succeeded.
6. Branch deletion is handled by GitHub's auto-delete setting. Don't try to delete branches.

## Merge without asking when
- Fixing typos, broken links, spacing, contrast or accessibility issues
- Making a change I spelled out exactly (copy, colors, values)
- All checks above pass and the review agent found nothing outstanding

## Stop and ask me first when
- A change alters what the copy says or means, beyond what I asked
- Something requires deleting files or pages
- Anything involves the Beehiiv embed, DNS, Vercel settings or domains
- A check fails and the fix isn't obvious
- You'd need to guess a fact (dates, handles, URLs, run club details). Use a visible placeholder and ask instead of inventing it.

## Reporting
Keep it short:
- What changed (files and a one-line summary each)
- Anything you couldn't do and why
- Anything I need to do by hand
Skip restating checks that passed unless I ask.
