# Daedalus Automations website

Static site for daedalusautomations.com, served by GitHub Pages from the `main` branch.

## Files

- `index.html`: the English homepage.
- `nl/index.html`: the Dutch homepage. Each homepage links to the other with the EN/NL switch in its header.
- `css/site.css`: the styles for every page.
- `automations/<name>/index.html`: one page per use case, in English.
- `nl/automations/<name>/index.html`: the Dutch version of each use-case page. Each English and Dutch page links to the other with the EN/NL switch in its header.
- `media/`: the demo videos and their preview images.
- `about/index.html` and `nl/over-ons/index.html`: the About page, in English and Dutch.
- `examples/index.html` and `nl/voorbeelden/index.html`: the gallery of examples, in English and Dutch.
- `examples/<name>/index.html`: five examples for fictional businesses: four websites (restaurant, accountants, webshop, eco-lodge) and a CRM application (crm). Each is one self-contained file with its own styles and script, marked `noindex` so search engines skip it. The homepages link to them from the `#examples` block inside `#build`.

## Updating the site in VS Code

1. Clone once: in VS Code run "Git: Clone" and paste `https://github.com/chivarao-ai/daedalus-site`.
2. Before each edit, open the Source Control panel and click Sync (or run "Git: Pull") to get the latest version.
3. Edit `index.html` and save. To preview, open the file in a browser.
4. In Source Control, write a short message, click Commit, then Sync.
5. The live site updates a minute or two later.

## Common edits

- **Homepage text:** change the English sentence in `index.html` and the Dutch one in `nl/index.html`. The FAQ questions also appear in the `FAQPage` block in the `<head>` of each homepage (it tells search engines and AI tools these are questions and answers); when you change an FAQ, change it there too.
- **Header menu and footer:** every page has the same menu and footer. When you change one, change it on every page: English pages link to `/`, Dutch pages to `/nl/`.
- **Prices:** the site shows no amounts. Packages say each project gets one fixed price in writing; that wording is in the `#packages` and `#faq` sections of both homepages and in the side card of each use-case page.
- **Websites & CRM:** the `#build` section of both homepages describes the website and CRM service.
- **Contact details:** search for `class="mail"` and change the email address in both the link (`href="mailto:..."`) and the visible text.
- **Videos:** replace the files in `media/` and keep the same file names, or update the `src` and `poster` paths in the `#demos` section.
- **Colours and fonts:** the `:root` block at the top of `css/site.css` holds the colour and font tokens.

## Adding or changing a use-case page

- To change a page, edit its `automations/<name>/index.html` and the Dutch copy in `nl/automations/<name>/index.html`.
- To add one, copy an existing folder, rename it, edit the text, do the same under `nl/`, add a card in the `#work` section of `index.html` (English link) and `nl/index.html` (Dutch link), and add both addresses to `sitemap.xml`. In the `<head>` of both pages, update the two `hreflang` links so each page points to its translation.

## Domain

The custom domain is set in the repository's Settings > Pages. GitHub stores it in a `CNAME` file in this folder; do not delete that file.

## Example sites

- To change an example, edit its `examples/<name>/index.html`. The banner at the bottom-left of each one links back to the gallery.
- To add or remove one, update the cards in `examples/index.html` and `nl/voorbeelden/index.html`, and the `#examples` list in both homepages.
- The example businesses are fictional and their forms send nothing; keep it that way so no one mistakes them for real companies.
