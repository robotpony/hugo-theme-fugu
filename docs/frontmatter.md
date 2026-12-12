# Frontmatter

Every frontmatter field Fugu reads, and what it changes. Fields are YAML, between `---` lines at the top of the file. Anything Fugu doesn't list here is left alone, so a site can keep its own fields; Blowfish's per-page fields (`showTableOfContents` and the like) still work too.

`hugo new content recipes/<name>.md` starts a recipe with every recipe field below, from Fugu's archetype.

## Recipes

```yaml
---
title: Dal tadka
tags: [soups, weeknight, vegetarian]
date: 2026-05-02
source: original
cuisine: Indian
servings: 4
prep_time: 10 min
cook_time: 25 min
---
```

| Field | Type | What it does |
| --- | --- | --- |
| `title` | string | The recipe's name. Also what `[[wiki links]]` match against, so keep titles unique. |
| `tags` | list of strings | Shown on the page and its card (a card fits two, fewer when it also shows a cuisine or a draft mark), and each one gets a term page. Plain words, no `#`. |
| `date` | date | `YYYY-MM-DD`, the date it was added. Shown as **Date** in the sidebar. **Updated** appears beside it when the page's last-modified date falls on a different day: from git with Hugo's `enableGitInfo`, or from a `lastmod` field. |
| `source` | string | The **Source** row in the sidebar. A URL (`https://…` or a bare `www.example.com/…`) becomes a link showing just its domain; anything else (`original`, `family`, a book title) shows as written. |
| `aka` | string | Other names for the dish: the **Aka** row in the sidebar. |
| `author` | string | The **Author** row, for a recipe by someone other than the site's author. |
| `servings` | number or string | How many people it feeds: `4`, `4–6`, `12+`. The **Serves** row; numbers and ranges scale along with the ingredients. |
| `portions` | string | What a batch makes when that isn't people: `1 loaf`, `2 pans`, `~500 ml`. The **Makes** row; scales like `servings`. |
| `prep_time`, `cook_time`, `total_time` | string | The **Prep**, **Cook**, and **Total** rows, as written: `20 min`, `~2 hr`, `20 min (plus an overnight rest)`. |
| `cuisine` | string, or a list | A chip on the card linking to its term page. Needs the `cuisine` taxonomy in the site config (below); without it, the chip is plain text. Only the first one shows on a card. |
| `summary` | string | The text on the recipe's card, in place of the intro's first paragraph. |
| `description` | string | The page's meta description and social preview text. Also the card text when there's no `summary`. Without either, both come from the intro. |
| `seoTitle` | string | The page's `<title>` and meta title, in place of `title` (Blowfish's). |
| `draft` | boolean | See below. |
| `working_on` | string | See below. |
| `pinned` | boolean | See below. |

The sidebar shows each row only when its field is set; nothing is filled in for you.

### `draft` and `working_on`

`draft: true` normally keeps a page out of the build. Fugu treats a draft as published but still changing, for sites that build drafts (`buildDrafts = true` in the config, or `hugo server -D`):

- A banner under the title saying the recipe is still changing, when the site sets `showDraftLabel = true` under `[params.article]`.
- A mark on its card, linking to the page that explains drafts when the site has one (`page` in `[params.fugu.development]`).
- `working_on: Less cumin, more tadka` adds that line under the banner.

The words come from `[params.fugu.development]` ([configuration.md](configuration.md)). New recipes from the archetype start as drafts; delete `draft` when a recipe is done.

Without `buildDrafts`, drafts behave as Hugo normally treats them: they aren't built at all.

### `pinned`

`pinned: true` floats a page to the top of its section's list, of its tag and cuisine pages, and of search results, and puts a pin on its card. A pinned build goes first among its blueprint's builds (the methods list, the build cards, and part navigation), but keeps its place by `era` on the lineage timeline. It works on recipes and on any other page. Keep it rare: it's for the two or three pages a reader should find first, not a general sort order.

## Drinks

Drinks are recipes (in the drink section, `drinkSection`, or anywhere recipes live) and take the same fields. Four more draw a small glass on the drink's card, beside its title and intro, and on the drink's page, in the sidebar under its facts (servings, times, dates):

```yaml
glass: mug                     # mug, wine, highball, rocks, bottle, pitcher
fill: [liqueur, coffee, cream] # bottom to top, one to three equal bands
ice: true
garnish: nutmeg                # lemon, fruit, nutmeg
```

- `glass`: the glass's shape. Without it there's no glass on the card or the page; an unknown one draws none and warns.
- `fill`: what's in it, bottom to top: `liqueur`, `coffee`, `cream`, `latte`, `tea`, `wine`, `sparkling`, `cola`, `water`, or `punch` (juice at the top fading to grenadine red at the bottom, where it sinks). Without `fill` the glass holds water, so every glass has a drink in it. An unknown key draws no band and warns (if none is left, it's water); a fourth and on are dropped.
- `ice`: `true` draws ice cubes in the drink.
- `garnish`: `lemon` (a wheel on the rim), `fruit` (pieces in the drink), or `nutmeg` (grated on top).

The colours are the site's `--kit-liqueur`, `--kit-cream`, `--kit-latte`, `--kit-tea`, `--kit-wine`, `--kit-water`, `--kit-punch` and `--kit-punch-bottom`, `--kit-ice`, `--kit-yellow-top` (sparkling) and `--sear` (coffee, cola), else Fugu's own (`fugu.css`).

## Taxonomy terms

A tag or cuisine can have its own page, `content/tags/<slug>/_index.md` (or `content/cuisine/<slug>/_index.md`), to give its term page a title and text.

| Field | On | What it does |
| --- | --- | --- |
| `title` | any term | The term's display name. |
| `description` | any term | Text under the title on the term page. |
| `short` | cuisine, principle tag | A shorter label for cards: `short: TH` for "Thai". The full name is still on the term page and in the chip's tooltip. |
| `principle` | tag | `true` makes the tag a principle (below). `params: {kind: principle}` does the same. |
| `params.kind` | tag | `method` makes the tag's page the methods list (see [Methods and blueprints](#methods-and-blueprints)). It goes under `params` because Hugo 0.159 to 0.164 fail the build on a top-level `kind`. |
| `essay` | principle tag | The page that explains the principle, as a content path: `reference/essays/win-the-fridge`. |
| `icon` | principle tag | The chip's icon, by name: an SVG in `assets/icons/principles/` (Fugu ships `leaf`; add your own there, drawn in `currentColor`). Without it, the chip has cycle arrows. |
| `card_label` | principle tag | `false` makes the chip on cards its icon alone, with the title as its tooltip, and it takes no slot in the card's top row. Pages still spell it out. |

### Principle tags

A principle is a tag that names an idea several recipes follow, such as using up what's in the fridge. With `principle: true`:

- Its term page shows the `_index.md` body as a definition, then the recipes that follow it, then everything else on the tag under "Reference & further reading".
- Recipes carrying the tag show it as a chip (the `short` label on cards) instead of a plain tag, with its `icon`. With `card_label: false`, a card shows the icon alone. Its chips and its page carry the class `principle-<slug>` (`principle-win-the-fridge`), for a site's CSS.
- The chip and term page link to its essay: the page named by `essay`, or else the first reference essay with the tag ([configuration.md](configuration.md), `referenceEssays`).

```yaml
---
title: Win the fridge
principle: true
short: WTF
description: Recipes built around what's already in the fridge.
---
Win the fridge is the practice of using what you have before it goes to waste.
```

## Methods and blueprints

A method is a page in the methods section (`content/methods/`, when the site has one) or the essay section's methods folder (`content/essays/methods/`, [configuration.md](configuration.md#methods-and-blueprints)). It takes the essay fields, and shows a method chip on its card and page.

A blueprint is a dish type made of parts, and it's a folder: one with an `_index.md` directly in the methods section or folder. What's in it comes from its subfolders, and everything else is in the body.

```
content/methods/burgers/
  _index.md                 the blueprint: /methods/burgers/
  parts/_index.md           optional: the parts' lead
  parts/patties.md          a part
  parts/seasoning.md
  builds/_index.md          optional: the builds' lead
  builds/drive-in-deluxe.md a build
```

The blueprint's `_index.md` gives its title, description, and definition (the body), which may end with a `## Further reading` section of links; its page shows the definition at the top and the pages the further reading links to in the sidebar.

`parts/` and `builds/` can each have an `_index.md`, whose body is a sentence or two shown above that folder's list on the blueprint's page: `parts/_index.md` at the top of the parts box (in place of the `partsLead` setting, [configuration.md](configuration.md#methods-and-blueprints)), and `builds/_index.md` above the build cards. Make it headless, so the folder has no page of its own (no `/methods/burgers/builds/`) and stays out of lists, search, and the sitemap. `[[Wiki links]]` work in it. Without one, the folder is a plain folder, and works the same apart from the lead. Either way the pages' URLs are the same.

```markdown
---
title: Burger builds
build:
  render: never
  list: never
---
These are the burgers I know and love, not a complete list.
```

```markdown
---
title: Burgers
description: "A burger is a patty and a build."
---
A burger is a stack of parts. Each part has its own method, and a build picks one option for each.

## Further reading

[[The quest for the perfect burger]], [[Burger night costing (2022)]].
```

Parts are the slots every dish of the type fills; a part's name is its title. Builds are named combinations that pick one option for each part. Two fields place them:

| Field | On | What it does |
| --- | --- | --- |
| `weight` | part | Its place in the blueprint's part order. |
| `era` | build | A date that places the build on the blueprint's lineage timeline, or a list of dates (`[1991, 2015, 2026]`) for a build with iterations. A date is a year (`1960`), an approximate year (`"c. 1900"`), or a decade (`"1950s"`); see [Lineage dates](#lineage-dates). The blueprint's page lists dated builds oldest first (a list by its earliest year), then the rest. |
| `lineage` | blueprint (`_index.md`) | Where its lineage timeline gets its entries: `builds` (each build's `era`), `table` (its history table), or `both`. Overrides `params.fugu.methods.lineage` ([configuration.md](configuration.md#methods-and-blueprints)), which is `builds` by default. |

When any build has an `era`, the blueprint's page shows a lineage timeline: each dated build as a dot on a track of decades, labelled with its title and era and linking to its page. Builds without an `era` are left off, and a draft build shows faint, so a build nobody has written yet can be a stub with its title, `era`, and `draft: true`. On a phone the timeline is a list.

A build that changed over time can keep one page and list its years, `era: [1991, 2015, 2026]`. The timeline draws a dot for each year, the first labelled with the build's title and its year and the later ones "↳ 2015", every one linking to its page, or to its `## Iterations` heading when it has one, so the page can say what changed in each. A build with a short `linkTitle` (`linkTitle: BCS` on "The BCS") labels its later dots with it instead, "2015 BCS"; its link's tooltip and aria-label still read "The BCS, 2015". The build's card and its pill on the methods list show the range, "1991–2026".

#### History tables

A blueprint can draw its type's history on the lineage without a page per dish. With `lineage: table` (or `both`), Fugu reads the first Markdown table in the blueprint's body whose first header cell is `Year`, one entry per row: its Year cell is the date, and its second column the name, a link's text when the cell is a link. A row that links one of the blueprint's builds with a `[[wiki link]]`, in any cell, is that build: a dot like any build's, linking to its page. Any other row is history, drawn lighter (a smaller grey dot and a muted name) and linked to its name cell's link when it has one, a page or any URL; without one it isn't a link.

```markdown
| Year | Casserole | What it was |
|---|---|---|
| 1769 | [Baked macaroni and cheese](https://en.wikipedia.org/wiki/Macaroni_and_cheese) | Elizabeth Raffald's macaroni in cream |
| 1791 | [Cottage pie](https://en.wikipedia.org/wiki/Shepherd%27s_pie) | Leftover roast under mash (see [[Cottage pie casserole]]) |
| c. 1900 | [Funeral potatoes](https://en.wikipedia.org/wiki/Funeral_potatoes) | Potatoes in a cheesy cream sauce |
| 1950s | [King Ranch chicken](https://en.wikipedia.org/wiki/King_Ranch_chicken) | Chicken and tortillas in canned soup |
```

With `both`, the builds' `era` and the table are drawn together. A build named in the table and with its own `era` is drawn once, at its `era`, and the build warns when the table's date isn't one of its dates. Other tables in the body are left alone.

#### Lineage dates

A date, in a build's `era` or a history table's Year cell, is one of:

| Form | Example | Drawn as |
|---|---|---|
| Year | `1769` | a dot at that year |
| Approximate year | `c. 1900` | a dot at 1900, labelled "c. 1900" |
| Decade | `1950s` | a short bar from 1950 to 1959 (a capsule along the track), labelled "1950s" |

In frontmatter, quote the two text forms (`era: "c. 1900"`). A date that's none of these is left off the timeline with a build warning, and `frontmatter.py check` reports it as an error.

A part's choices aren't pages: they're a table under `## Options` in the part's page, shown there as written. Fugu also reads the first column as the part's options for templates to use (`blueprint/info.html`, with a trailing parenthetical dropped: "Thick (170 g and up)" is "Thick"), though no page lists them elsewhere now.

```markdown
## Options

| Option | Pick it when | Changes |
|---|---|---|
| Thin (115–140 g) | Most of the time | Cooking: griddle, flip once |
| Thick (170 g and up) | You want a pink centre | Cooking: grill or reverse sear |
```

A build's picks, profile, history, and recipes are in its body, under whatever headings the site uses; Fugu draws any ```` ```stack ```` block where it's written, and the first one, small, on the build's card. Recipes carry no blueprint fields: a part or build lists its recipes in its body with wiki links.

```markdown
---
title: Drive-in deluxe burger
tags: [method, burgers]
era: 1960
description: "A thin, griddled patty under cold lettuce, tomato, onion, and pickles."
---
Deluxe means lettuce and tomato.

## Picks

Cold crunch and sharp against a salty patty.

- **Burger patties:** One thin patty, 140 g
- **Burger cooking:** Griddled hot, flipped once
```

The methods list is the methods section's page (`content/methods/_index.md`) when the site has one, else the method tag's own page, `content/tags/method/_index.md` with `params: {kind: method}`; either way, its body is the definition at the top.

## Pages at the site's root

A page directly in `content/`, such as `content/about.md`, gets the reading sidebar, which can show:

| Field | Type | What it does |
| --- | --- | --- |
| `stats` | boolean | `true` adds "The cookbook in numbers": counts of recipes, and of cuisines, essays, methods, and reference guides when the site has any. Each row links to its section, or to the cuisine list. |
| `start_here` | list of strings | A "Start here" list of hand-picked pages, by title, matched the same way as wiki links. |

```yaml
---
title: About
stats: true
start_here:
  - Plain rice
  - Dal tadka
---
```

## Essays, reference pages, and the log

These use the same `title`, `tags`, `date`, `description`, `summary`, `draft`, `working_on`, and `pinned` fields as recipes, with the same effects. The recipe-only fields (`servings`, the times, `source`, and so on) are ignored on them.

A reference essay's `summary` (or `description`, or else its first paragraph) gives its glossary entry: the first sentence is what its popover shows when a `[[wiki link]]` points at it, and what the glossary page lists. An `also` list gives the term's other forms, as on a glossary entry.

## In `recipes/index.json`

When the recipes section's `_index.md` sets `outputs: [HTML, RSS, JSON]` (JSON is the part that matters here), Fugu writes `/recipes/index.json`, one entry per recipe, with `title`, the file's slug, `date`, `tags`, `cuisine`, `servings`, `portions`, `source`, `prep_time`, `cook_time`, `draft`, `working_on`, a word count, and flags for whether the recipe has a Mechanic, Variations, Notes, or a formula diagram. Pages in the drink section (`drinkSection`) are listed too, and each entry's `section` says which folder it's from. It's meant for scripts and tools that ask questions about the whole collection.
