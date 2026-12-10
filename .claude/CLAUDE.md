# APK Law website (apklaw.in)

A static site for an advocate practising in Bengaluru, served by GitHub Pages
from `main`. The owner is a lawyer, not a developer: explain things in plain
language and avoid jargon.

## Ground rules

- **Restraint.** Bar Council of India rules restrict advertising and
  solicitation by advocates. Do not add marketing language, practice-area
  pages, client names, testimonials, calls to action, analytics, cookies or
  tracking. Leave the Notice on the home page exactly as it is.
- **No third parties.** Fonts are served from `assets/fonts/`. Never add Google
  Fonts, CDNs or external scripts. The Notice tells visitors the site contacts
  no one but the host.
- **Hidden from search engines (owner's choice, December 2026).** The owner
  wants the site reachable by its address and by links they send, but not
  found by searching their name. Every page carries
  `<meta name="robots" content="noindex">` after the viewport line;
  `update_site.py` adds it to new articles and `check_site.py` fails if a
  page lacks it. `robots.txt` must keep `Allow: /` (blocking crawling would
  stop search engines seeing the noindex) and must not list the sitemap.
  Keep this until the owner says they want the site to appear in search
  again; then remove the tag from every page, from `update_site.py` and the
  skeleton below, drop the check, and restore the `Sitemap:` line.
- **The author's words are final.** When turning text into a page, never
  reword, correct, summarise or "improve" the author's writing, citations or
  punctuation. If something looks like a typo, point it out and ask; do not
  change it. The one standing exception: quotation marks and apostrophes are
  always curly (see "Quotation marks" below), at the owner's instruction.
- **Check before every pull request.** Run both checks (see "Checking the
  site" below); both must report "No problems found".
- **Changes go through a pull request** from the working branch into `main`.
  For a **new article**, the owner has agreed that you merge it yourself once
  every check under "Before opening the pull request" passes, then send the
  owner the link, a preview screenshot and the share card. Any other change to
  the site (design, text on existing pages, settings) waits for the owner's
  approval before merging.

## Publishing a new article

The owner will usually paste the article text into the chat. Before building
the page, make sure you have:

1. **Title**
2. **Month and year** to show, e.g. "March 2027"
3. **Subject**: one of General Commercial, Corporate/M&A or Regulatory
4. **The text**, with its headings and any footnotes or tables

Ask for anything missing. Suggest a file name made of short lowercase keywords
joined by hyphens, in the style of the existing ones (e.g.
`arbitral-seat-venue-indian-arbitration-law.html`), and confirm it, because it
becomes the permanent web address.

### The article page: `articles/<file-name>.html`

Use this skeleton. Copy the stylesheet version (`?v=N`) from `index.html`.

```html
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex">

<title>TITLE</title>

<link rel="icon" type="image/png" sizes="32x32" href="/assets/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/assets/favicon-16x16.png">
<link rel="icon" href="/assets/favicon.ico">

<link rel="apple-touch-icon" sizes="180x180" href="/assets/apple-touch-icon.png">

<link rel="icon" type="image/png" sizes="192x192" href="/assets/android-chrome-192x192.png">
<link rel="icon" type="image/png" sizes="512x512" href="/assets/android-chrome-512x512.png">

<link rel="stylesheet" href="/css/styles.css?v=N">

</head>

<body>

<header>

<a class="back-link" href="/articles/">← Notes and Reflections</a>

<h1 class="article-title">
TITLE
</h1>

<div class="article-date">MONTH YEAR</div>

</header>


<main class="article-body">

<h2>I. Introduction</h2>

<p>
First paragraph.
</p>

<!-- ... the rest of the article ... -->

<div class="article-disclaimer">
<p>This article is provided for general informational and discussion purposes only and does not constitute legal advice, legal opinion, or a recommendation. It should not be relied upon as a substitute for obtaining professional legal advice in relation to any specific matter. This article has been prepared for publication on the website and other professional platforms and therefore does not follow formal legal citation conventions. The views expressed are personal to the author.</p>
</div>

</main>


<footer>
© 2026 APK Law, Advocates
</footer>

</body>
</html>
```

Formatting conventions, as used in the existing articles:

- **Headings:** `<h2>`, numbered with Roman numerals as the author writes them
  ("I. Introduction", "II. …").
- **Paragraphs:** each in its own `<p>`.
- **No added italics.** Keep the text exactly as pasted; do not italicise case
  names or anything else unless the owner asks. (Some older articles have
  italicised case names; leave those as they are.)
- **Quoted extracts** from statutes or judgments: `<blockquote>`.
- **Footnotes:** a marker in the text, `<sup>1</sup>`, and the notes at the end
  of the article, inside `<main>` and before the disclaimer:

  ```html
  <div class="article-notes">
  <h2>Notes</h2>
  <ol>
  <li>First note.</li>
  </ol>
  </div>
  ```

- **Tables:** a caption, then the table:

  ```html
  <p class="table-caption">Caption</p>
  <table class="article-table">
    <thead><tr><th>Heading</th></tr></thead>
    <tbody><tr><td>Cell</td></tr></tbody>
  </table>
  ```

- Escape `&` as `&amp;` in the text, and `<` and `>` as `&lt;` and `&gt;`.
  Keep the author's dashes as given.
- **Quotation marks:** always curly. The owner asked for this ("always
  curly"): turn every straight `"` into “ or ” and every straight `'` into ‘
  or ’ (apostrophes, as in company’s and founders’, are ’), in the article
  text, its title, the archive entry and the description. `check_site.py`
  reports any straight quotation mark left in an article. Change nothing
  else in the author's punctuation.
- The footer reads "© YEAR APK Law, Advocates" with the same year as the other
  pages. The automatic jobs keep the year current on every page.
- The browser-tab `<title>` is the article title exactly, with nothing added
  (no "- APK Law").

See `articles/director-liability-labour-codes-india.html` for an article with
footnotes and tables.

### The archive entry: `articles/index.html`

Add one entry to the list, which runs newest first by date:

```html
    <li data-subject="SUBJECT" data-year="YEAR">
      <a href="FILE-NAME.html">
        <span class="art-title">TITLE</span>
        <span class="art-year">YEAR</span>
      </a>
    </li>
```

`SUBJECT` is `general-commercial`, `corporate-ma` or `regulatory`.

### Everything else happens automatically

When the change reaches `main`, the GitHub Actions workflow
`.github/workflows/update-site.yml` runs `.github/site-tools/update_site.py`,
which makes the share card (`assets/share/<file-name>.jpg`), adds the
description, Open Graph, canonical, feed and schema.org tags and the
Earlier/Later links script, and updates `sitemap.xml` and the RSS feed
(`feed.xml`). It only adds what is missing and never changes the article's
words.

To let the owner see the finished result before merging, run the script
locally (`pip install pillow`, then `python3 .github/site-tools/update_site.py`
from the repository root) and commit what it produces; the workflow then finds
nothing left to do. The description it adds is the first paragraph, cut to
about 200 characters. If the owner wants a different summary for search results
and link previews, put it in `<meta name="description">` before running the
script.

### Before opening the pull request

- Run both checks (see "Checking the site") and save previews of the new
  article: `node .github/site-tools/check_pages.js --shots preview --page /articles/<file-name>.html`.
  Look at the screenshots yourself: headings, footnotes, tables, the
  disclaimer and the Earlier/Later links.
- Check the archive list shows the article in the right place and under the
  right subject filter.
- Show the owner the share card image.
- In the pull request and in the chat, list anything you were unsure about
  (suspected typos, heading levels).

Then merge (see Ground rules), confirm the workflow run succeeded, and send
the owner the live link, the preview and the share card. If you were unsure
about anything, ask before merging instead.

## Checking the site

Two tools in `.github/site-tools/` (setup and details in its `README.md`):

```
python3 .github/site-tools/check_site.py     # the files: needs only Python
node .github/site-tools/check_pages.js       # real browser: needs Node + Playwright
```

- `check_site.py` checks the archive list, sitemap, links, tags, share cards,
  stylesheet version, that nothing loads from another website, and that the
  Notice wording is unchanged. "Notes" it prints (such as a link-preview title
  that differs from the page title) are wording choices for the owner, not
  errors; mention them, don't change them.
- `check_pages.js` opens every page at laptop and phone size and checks the home
  page fits the window at eight common laptop and monitor sizes. Add
  `--shots preview --page /path.html` to save screenshots for the owner.

A third tool, `python3 .github/site-tools/check_live.py`, checks the live site
at apklaw.in (pages answer over https, certificate, latest version live). It
needs internet access to apklaw.in, which some cloud sessions don't have.

**Monthly self-check:** `.github/workflows/monthly-check.yml` runs all three on
the 1st of each month and keeps the footer year current. If something fails it
opens a GitHub issue labelled `site-check` (GitHub emails the owner) and closes
it once everything passes again. If the owner asks you to look at such an
issue, read it and the linked workflow run, fix the cause, and run the checks.

Run both before every pull request and report what they said. If Playwright is
not installed, follow the README's one-time setup; don't skip the check.

## Design rules (don't undo these)

- **Fonts** are Playfair Display (headings) and EB Garamond (text, with its
  italic), served from `assets/fonts/`. Add no other fonts.
- **Stylesheet version.** Every page links `css/styles.css?v=N`. After any
  change to `css/styles.css`, raise N by one on all pages (home, 404, archive and
  every article), so visitors' browsers fetch the new file. The automatic job
  also brings articles in line with the version used by `index.html`.
- **Earlier/Later links script.** Articles load `js/article-nav.js?v=N`. After
  any change to that file, raise `NAV_VERSION` in `update_site.py` and run it;
  it updates the version on every article. The script reads the archive list
  with `cache: 'no-cache'` so a just-published article finds its neighbours.
- **Shared styles live in `css/styles.css`**, including those for article
  tables (`article-table`, `table-caption`), footnote markers and the Notes
  section (`article-notes`). Don't add `<style>` blocks to individual pages.
- **Paragraphs are justified, without automatic hyphenation**, on every screen
  size, phones included. The owner chose this, and also chose to keep the
  article disclaimer justified when offered ragged-right alignment for it.
- **Colours for text:** body text `#2b2b2b` and secondary text (back links,
  dates, years, footer, "Bengaluru") `#5c5c5c`, which keep at least 4.5:1
  contrast on the paper, including where it is shaded near the edges. The
  owner chose `#5c5c5c` over the earlier `#666` once the shading was added.
- **The background** is the paper texture (`assets/paper-grain.jpg`), shaded
  very slightly darker towards the edges of the window (`body::before` in
  `css/styles.css`), on every page. The shading lies over the whole page,
  multiplied in, so anything with its own paper background (such as the
  archive's sticky filter bar) is shaded the same as the page around it.
  The owner chose this over a gold border and a faint tree watermark; don't
  add borders, watermarks, photographs or patterns.
- **Pale gold `#c8a46b` is the site's accent**, for the thin rules, borders,
  and the colour links turn on hover. The owner chose it deliberately ("it
  doesn't shine, but it has value"); don't replace it with a deeper gold.
- **Keyboard focus** turns a link or button pale gold, as on hover, with no
  outline box. The owner doesn't want boxes around focused items.
- **The footer** reads "© YEAR APK Law, Advocates" on every page; the
  automatic jobs keep the year current.
- **Printing.** An article prints (or saves as PDF) on white A4 with the name
  block at the top (tree, "APK Law, Advocates", gold rule, "Bengaluru"),
  drawn in the same proportions as on screen (the tree close above the name
  and a short gold rule that fades at both ends); black text; tables that
  don't split a row across pages; and a footer ending "· apklaw.in". The paper, shading, back link and Earlier/Later
  links don't print. This lives in the `@media print` section of
  `css/styles.css`; keep its name block in step with the name block rule
  below.
- **No section links or clickable footnotes.** Headings and footnote numbers
  stay plain text. The owner tried "§" section links and linked footnotes and
  had them removed as out of keeping with the site; don't add them, or
  anything like them, again.
- **The name block** is the tree logo, "APK Law, Advocates" with its gold
  rule, and "Bengaluru" beneath in ordinary lettering (`.site-place`, grey), as
  on a letterhead. The owner chose ordinary lettering over capitals, and close
  spacing around "Bengaluru". It is the same everywhere the logo and name
  appear together: the home page, the 404 page and every share card (each
  article's card and `assets/share/default.jpg`, all drawn by `make_card` in
  `update_site.py`). Any change to the name block is made in all of these
  places in the same pull request, without the owner having to ask for each.
  The 404 page's footer sits at the foot of the window, as on the home page.
  On screens 900px and wider the 404 page (`body class="notfound"`) shares
  the home page's sizing rules for the header, name block and footer, so
  the tree, name and "Bengaluru" are exactly the same size on both pages,
  Windows included; keep `body.notfound` next to `body.home` in those rules.
  After changing `make_card`, raise `CARD_VERSION` in `update_site.py` and run
  it; it makes every card again, the default card included.
- **Archive filters on phones** (700px and narrower) sit on two even lines,
  "All · General Commercial" and "Corporate/M&A · Regulatory", without the
  "Filter by" label, so no line starts with a separator dot.
- **The home page** (`index.html`, `body class="home"`):
  - Phones and small tablets (under 900px): one column, in the order Notice,
    Notes and Reflections, The Practice.
  - 900px and wider: two columns. The Notice is on the left; Notes and
    Reflections (with "The Writings" button), a thin rule, then The Practice are
    on the right. A faint vertical rule separates them.
  - At 900px and wider, every size on the home page comes from one unit,
    `--fs = clamp(14px, min(1.18vw, 2.3vh), 24px)`: text, headings, button,
    logo, title, header and footer spacing, and the column width
    (`65.5 × --fs`). Because it follows the window's height as well as its
    width, the whole page, footer included, fits the browser window without
    scrolling. Don't replace these with fixed sizes. On short windows (640px
    high or less) the space around the columns is trimmed slightly so the
    page still fits once the text reaches its 14px minimum.
  - Windows laptops usually scale the display to 125% or 150%, which leaves
    the browser window at least twice as wide as it is tall. For such windows
    (`min-aspect-ratio: 2/1`) the owner wanted the home page and the archive
    to look the same size, as on a Mac. The logo, the space around the
    columns, and the line and paragraph spacing (line height 1.42) are
    slightly smaller so larger home text fits. Up to 1600px wide, the home
    `--fs` is the larger of the usual formula and
    `min(min(1.25vw, 2.5vh) + 1px, 17px)`, i.e. at most 17px like the
    archive; wider windows use `max(usual, min(1.25vw, 2.5vh, 18px)) + 1px`.
    On windows 620px high or less (Windows at 150%) the archive and 404
    page have a 15px root instead of 16px, so their text is about 1px
    smaller, matching the home page. Articles keep their reading size. The
    column width stays `65.5 × --fs`: the owner tried wider columns (78)
    and found the long lines uncomfortable, so don't widen them. Mac
    windows are not that wide and are unaffected.
  - The width ratio 65.5 was chosen because ratios from 64.5 to 67 leave no
    justified line with stretched word gaps at any common size. If the home page
    text changes, run `check_pages.js`; if it reports wide gaps or scrolling,
    test other ratios in that range rather than adding hyphens or changing the
    owner's words.
  - The text of the Notice and of The Practice is the owner's. Change it only
    when they ask. `check_site.py` holds a fingerprint of the Notice and fails
    if its wording changes; if the owner does ask, update the fingerprint it
    prints.

## Planned identity change (agreed, not yet live)

The owner approved this design in December 2026 after mock-ups, to go live
when they move to full-time practice. **Don't build it until the owner says
"go ahead".** When they do, it replaces the design rules above that it
contradicts, and the rules above should then be updated to match. Make it in
one pull request, run both checks, show the owner previews, and wait for
their approval before merging.

- **One typeface throughout: EB Garamond.** Playfair Display is dropped
  everywhere (home headings, article titles and headings, table captions,
  404 page, share cards, print); remove its font files and `@font-face`
  rules. Add EB Garamond SemiBold (600) and Bold (700), latin and
  latin-ext, from the same free family (SIL Open Font License), served from
  `assets/fonts/` like the existing Garamond, and make sure `update_site.py`
  has a Garamond Bold font for the cards. No third-party fonts; the owner
  considered Perpetua and chose Garamond so that everyone sees the same and
  no licence is needed.
- **Name block (home, 404, share cards, print):** no tree logo. "Anirudh
  Prasanna Kumar" in Garamond Bold (letter-spacing about 0.06em), the short
  gold rule, then "Advocate" in Garamond regular (grey, letter-spacing about
  0.08em) in place of "Bengaluru". Add a little space above the name where
  the tree was, and trim it on short windows so the home page still fits at
  every size `check_pages.js` tests.
- **Headings:** the four home page headings (Notice, Notes and Reflections,
  The Practice) and "The Writings" button in Garamond regular; article
  titles and section headings in Garamond SemiBold.
- **The Practice text:** replace with the owner's text in
  `.github/next-identity/practice-text.txt`, word for word (curly quotes
  rule applies). Update the Notice fingerprint only if the Notice changes
  (it doesn't).
- **Footer:** "© YEAR APK" on every page; update the footer rule,
  `update_footer_year()` and `check_site.py`'s footer check to match.
- **Browser-tab icon:** `.github/next-identity/favicon-a.svg`, a Garamond
  "A" inside a thin ring (the owner chose the thin ring, with the "A" at 44%
  of the icon's height), adaptive: bronze #947037 in light mode, muted gold
  #c8a46b in dark. Link it as `<link rel="icon" type="image/svg+xml">`. For
  Safari and phone home screens, generate PNG/ICO fallbacks of the same
  ring and "A" in muted gold on dark ink (#2b2b2b). Replace the tree
  favicons.
- **Share cards:** redraw with the new name block (raise `CARD_VERSION`).
- **Printed letterhead:** the same name block, no tree.
- **Browser-tab titles** (decided by the owner): home page "APK |
  Bengaluru"; archive "Notes and Reflections | APK"; 404 page "Page Not
  Found | APK"; articles keep the article title alone.
- **Everywhere else "APK Law" appears** (decided by the owner):
  - archive back link: "← Home";
  - home page link-preview title (`og:title`): "APK | Bengaluru"; archive:
    "Notes and Reflections | APK";
  - home and archive descriptions (`description`, `og:description`,
    `og:image:alt`): "APK Law, Advocates, Bengaluru" becomes "APK,
    Bengaluru", the rest of the wording unchanged;
  - site name in link previews (`og:site_name`): "APK", on every page;
  - schema.org data on every page and in `update_site.py`: author is the
    owner as a Person, "Anirudh Prasanna Kumar"; publisher is "APK";
  - RSS feed title: "APK: Notes and Reflections", in `feed.xml`, in
    `update_site.py` and in the feed link on every page.
  After the change, no "APK Law" should remain anywhere in the site, except
  in this file's history notes.
- **Clean-up, in the same pull request, so the old and new can't clash:**
  - remove everything the old identity used: the tree image
    (`assets/logo.png`) and tree favicons, the paper-grain image, the
    Playfair font files and `@font-face` rules, the old share cards (all redrawn), and any CSS that
    only styled the tree or Playfair;
  - point the home page's schema.org `logo` to the new icon, and make the
    home page's share-image description (`og:image:alt`) the owner's name;
  - rewrite the design rules above (fonts, name block, footer, printing,
    article skeleton and footer line) so they describe the new identity
    only, with no mention of the tree, Playfair or "APK Law";
  - add a check to `check_site.py` that fails if "APK Law", "Playfair" or
    `logo.png` appears anywhere in the site, so the old identity can't
    creep back in;
  - finally delete this "Planned identity change" section and the
    `.github/next-identity/` folder, since the plan is then done.
- **Background:** no paper grain. A plain warm cream, `#f6f1e7`, on every
  page, keeping the soft edge shading but much lighter than now (the owner
  chose 6%): `radial-gradient(ellipse at center, rgba(0, 0, 0, 0) 60%,
  rgba(110, 85, 50, 0.06) 100%)` in `body::before`, still multiplied over
  the whole page so the archive's sticky filter bar matches (give the bar
  the same plain cream instead of the grain image). Delete
  `assets/paper-grain.jpg`, and draw the share cards on the same cream
  without grain. Re-check text contrast on the new background (it improves).
- **Unchanged:** the web address apklaw.in, the email info@apklaw.in, the
  Notice, the articles' text, the pale gold, and the print footer
  "· apklaw.in".

## Working from any Claude Code session

The site is plain files on GitHub, and the automatic job runs on GitHub, so it
can be maintained from Claude Code on the owner's computer or in the cloud
alike. Work on a branch, open a pull request into `main` (with the GitHub tools
available in the session, or by pushing the branch and asking the owner to
open it on github.com), and follow the merge rule in Ground rules. After a
merge that touches `articles/`, confirm the "Update search and sharing
details" workflow run on GitHub succeeded.

