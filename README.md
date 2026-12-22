# Vraid Systems

[Jekyll](https://jekyllrb.com/) on GitHub Pages builds this site from pushes to this repository.

## Where things live

- `index.html`, `es.html`, `fr.html`, `ru.html`: home page shells. Each one includes `_includes/home.html`.
- `_data/home.yml`: home page copy per language (role, model table, work streams, network, case notes).
  Every work stream uses the same four beats in the same order. Translated pages show goods and
  software as cards and land recovery as one line (`streams_note`), since those readers mostly
  contract with the Alberta entity.
- `en/`, `es/`, `fr/`, `ru/`: policy pages (privacy, conduct) as Markdown, using `_layouts/policy.html`,
  and the Work With Us page (`work-with-us.html`, `ref: partners`), which includes `_includes/partners.html`.
- `_data/i18n.yml`: shared UI strings (nav, CTA, buyer terms, partner terms, entity labels, month names) per language.
- `_data/entities.yml`: contracting entities shown on the site and in the JSON-LD.
  Only public-record identifiers go here. Never add EINs, insurance policy numbers, or bank details.
  An entity may set `page_ref` to the `ref` of a page about it; its card then links to that page.
  Vraid Systems LLC (`co_llc`) is services only: it has its own page (`en/vraid-systems-llc.md`,
  `ref: llc`), and it stays out of `states` in `_data/primes.yml` and out of the capabilities statement.
- `_includes/`: home, partners, nav, terms, and entity sections shared by all languages.

## Languages and translations

Languages are listed in `languages:` in `_config.yml`. The first one is the source
language and the `x-default`.

Pages that are translations of each other share a `ref` in front matter, and each
sets its `lang`. The hreflang tags, the footer language switcher, the footer policy
links and `sitemap.xml` all find translations by `ref`, so nothing lists URLs by hand.
A language with no translation of a page links to that language's home page instead.

To translate a policy page, copy `en/<page>.md` to `<lang>/<page>.md`, keep `ref`
and the `{#anchor}` heading IDs, and translate the rest.

`revised` on an English policy page is the date its text last changed. On a
translation, `revised` is the date of the English text it was translated from.
When the English page is revised and a translation is not, the translation shows
a notice saying so until its `revised` catches up. Every translation also says
the English version prevails.

To add a language: add it to `languages:`, add its block to `_data/i18n.yml`,
and add a home page (`<lang>.html` with `ref: home`).

## Development

1. `sudo apt install build-essential ruby ruby-bundler ruby-dev nodejs npm`
1. `bundle install && npm install`
1. `npm run watch:css` in one terminal, `bundle exec jekyll serve` in another.

## Prime contractor page and capabilities statement

- `en/primes.html` (`ref: primes`) includes `_includes/primes.html`; its copy lives in `_data/primes.yml`.
  It is English only and shows only the Colorado and Wyoming entities (`states:`). The "For Primes"
  nav link appears only in languages that have a `ref: primes` page.
- Field scopes (demolition, clearing, excavation, debris) are never signed by a Vraid Systems
  company. The Colorado and Wyoming companies (`co`, `wy`) are goods, technology and software only:
  neither is set up to act as contractor of record. The crew or its general contractor holds the
  contract and Vraid Systems LLC (`co_llc`) does the bid and paperwork. For the same reason the site
  preparation codes (NAICS 238910, ISIC 4312, NACE 43.12) are not listed.
  `holds_rows` and `entity_scopes` in `_data/primes.yml`, `no_field_scope` in `_data/i18n.yml`, the crew
  terms (`crews_items`) and the capabilities statement all say this. Change them together, and only
  after the entity's insurance and operating agreement cover the new work.
- On the home page, say who signs field work once, in the Land & Watershed Recovery card, and keep the
  hero and "The Vraid Model" free of exceptions by writing claims that hold for every stream. The
  formal line is `separate_companies` in `_data/i18n.yml` (footer, every page).
- Insurance sentences name the companies they cover. Do not write "each US entity": Vraid Systems
  LLC is insured separately for its own services.
- `assets/vraid-systems-capabilities.pdf` is built from `_capabilities/statement.html` (one page,
  US Letter). Jekyll skips `_capabilities/`, so the source is never published. After editing it, run
  `npm run build:capabilities` (needs Google Chrome) and commit the PDF. Keep its scopes in step with
  `_data/primes.yml` and its identifiers with `_data/entities.yml`.

## CSS

Tailwind is compiled, not loaded from the CDN. GitHub Pages does not run npm, so
`assets/css/site.css` is committed. After adding or changing Tailwind classes, run
`npm run build:css` and commit the updated `site.css`.
