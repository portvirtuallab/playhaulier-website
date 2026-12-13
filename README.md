# Play Haulier · website

The public website of **Play Haulier**, the simulated road carrier of the
[Port Virtual Lab](https://www.pvl.one) community, operated by Escola Europea –
Intermodal Transport. It is a training company: prices, fleet and documents are
for teaching.

It replaces the old Google Site at `sites.google.com/playpcs.com/playhaulier`.

**Live:** https://portvirtuallab.github.io/playhaulier-website/

## What is here

One static page, no build step and no dependencies. Open `index.html` in a
browser and it works.

```
index.html     the whole site: HTML, CSS and JavaScript in one file
img/           photos (hero, services, fleet)
assets/        brand assets from the previous version
```

## Sections

Every section has a link a teacher can share:

| Section | Link |
|---|---|
| Services (transport, logistic, distribution) | `#services` |
| Company and the map of quotable countries | `#company` |
| Containers: 10 types, drawn to scale, Hapag-Lloyd data | `#equipment` |
| Transport cost calculator (container, loose cargo, air) | `#calculator` |
| Delivery simulator | `#simulator` |
| News: DeCA and e-CMR, with a quiz | `#news` |
| Resources: guides and tools | `#documents` |
| PVL Cargo Flow | `#pvl` |
| Fleet | `#fleet` |
| Quality and sustainability: CO₂ formulas and calculator | `#emissions` |
| Partners | `#partners` |

## Editing

All copy sits in `index.html`. Data that changes often lives in JavaScript
arrays near the end of the file:

- `CF` country tariff factors, `EXC` / `EXL` extra charges, `AIR` air tariff
  (calculator)
- `C` container specifications
- `D` resources (guides and tools)
- `FL` fleet vehicles
- `PR` default parameters of the emission formulas

Commit to `main` and GitHub Pages republishes in about a minute.

## Credits

Photos: [Unsplash](https://unsplash.com) (free licence). Map: Natural Earth
(public domain). Container data: Hapag-Lloyd container specifications.
Emission factors: ECTA–Cefic guidelines and the GLEC Framework.
