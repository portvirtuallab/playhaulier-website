# Play Haulier · website

The public website of **Play Haulier**, the simulated road carrier of the
[Port Virtual Lab](https://www.pvl.one) community, operated by Escola Europea –
Intermodal Transport.

It replaces the old Google Site at `sites.google.com/playpcs.com/playhaulier`,
which could not carry the PVL.ONE visual identity (Google Sites allows no custom
CSS or fonts).

**Live:** https://portvirtuallab.github.io/playhaulier-website/

## What is here

One static page, no build step and no dependencies. Open `index.html` in a
browser and it works.

```
index.html                                  the whole site
assets/brands/play-haulier/                 brand assets
  logo-haulier-services.png                 the logo
```

The seven sections of the old site are kept as hash routes, so every page has a
link a teacher can share:

| Page | Link |
|---|---|
| Home | `#home` |
| Company | `#company` · `#location` · `#data-reports` · `#quality` |
| Services | `#services` · `#transport` · `#logistic` · `#distribution` |
| Equipments | `#equipments` · `#containers` · `#our-fleet` |
| Haulier Calculator | `#calculator` |
| Simulation | `#simulation` |
| Place an order | `#order` |

## Editing

### Text

All copy sits in `index.html` inside the matching `<section class="view" id="v-…">`.
There is no CMS: edit the HTML, commit, and GitHub Pages republishes in under a
minute.

### Adding a page

1. Add a `<section class="view" id="v-your-page" hidden>` block.
2. Add `"your-page"` to the `VIEWS` array at the bottom of the file.
3. Add `"your-page":"<top level item>"` to the `TOP` map, so the right menu item
   lights up.
4. Link to it with `href="#your-page"`.

Use only ASCII letters, digits and hyphens in the id.

### Colours and type

Every colour is a CSS custom property in the `:root` block at the top of the
`<style>`. Two groups, and they must not be mixed:

- **PVL.ONE frame** (`--navy`, `--blue`, `--cyan`, `--amber`, `--ink`, `--muted`,
  `--line`, `--panel`) — the whole page: header, navigation, headings, body text.
  Taken from the Port Virtual Lab design system.
- **Play Haulier** (`--h-lime`, `--h-navy`, `--h-teal`, `--h-teal-dark`) — carrier
  components only: the hero band, service cards, the quote button. The five
  `--b1…--b5` block colours are the logo's cargo squares and are decorative only.

Rules worth keeping:

- Lime is a **background** with navy text. Never lime text on white — it fails
  contrast.
- Primary buttons inside Haulier components use `--h-teal-dark` with white text,
  the same as the old site's "Request a QUOTE".
- One primary button per page.
- Sora for headings, Inter for body and interface, Nunito 900 **only** for the
  "Play Haulier" wordmark in the header.
- Corners: 12px buttons, 20px cards, 28px large panels.

### Images

Put brand assets under `assets/brands/play-haulier/`. Export to WebP where you
can. Every image needs real `alt` text.

Still to bring over from the old Google Site: the truck-at-sunset hero, the
Transport / Logistic / Distribution illustrations and the container photos. The
container photos are credited to marineinsight.com, cnc-line.com and
multitank.es — **those credits must travel with the images.**

## What this site does not do

It holds no data and asks for no PIN. The tools it links to do:

- **Haulier Calculator** → the quote desk in
  [pvl-cargoflow](https://github.com/portvirtuallab/pvl-cargoflow), which stores
  quotations in a Google Sheet through Apps Script and checks the institution
  PIN server-side.
- **Simulation** → the CargoFlow lab itself.

If a form is ever added here that has to save something, follow the house
pattern of the other PVL tools: a Google Apps Script web app writing to a Google
Sheet, with the `/exec` URL in a `config.js`, and the PIN checked in the script
and never in the browser.

## Pending content

Two pages are placeholders, because the old site had nothing on them:

- **Data & Reports**
- **Quality / Sustainability**

## Disclaimer

Play Haulier exists only in the virtual world. It offers no real services and
any resemblance to reality is purely coincidental. This site is part of a
training programme based on simulated companies and operations; it has no
commercial validity and implies no commitment on the part of the participating
companies.
