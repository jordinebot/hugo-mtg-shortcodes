# hugo-mtg-shortcodes

A standalone Hugo Module that ships **Magic: The Gathering shortcodes** — inline mana and set symbols, hover-preview card references, fanned-hand "combo" displays, tournament-match callouts, and draft-summary callouts — backed by the [Scryfall](https://scryfall.com/) API, the [Mana icon font](https://mana.andrewgioia.com/), and the [Keyrune set icon font](https://keyrune.andrewgioia.com/).

> **Note:** this module has been 100% vibe-coded — built iteratively through conversation with an AI assistant rather than from a formal spec. It builds, the shortcodes work, and the demos render — but expect rough edges, incomplete corners, and choices that haven't been stress-tested. Bug reports and PRs welcome.

## What's inside

- **`mana`** — inline mana symbols rendered from a `{W}{U}{B}{R}{G}` cost string. Uses the Mana icon font.
- **`guild`** — inline colour-group name with a hover tooltip showing its mana symbols. Supports the ten Ravnica guilds and ten three-colour groups (including Bant and Temur).
- **`tier`** — inline tier-list ratings such as `S`, `A+`, or `B-`, rendered as compact coloured squares.
- **`set`** — inline expansion symbols rendered from an MTG set code. Uses the Keyrune icon font.
- **`set-name`** — an inline set symbol and set name linked to its Scryfall set page.
- **`card`** — full-size card preview block (image + name + type line), fetched from Scryfall. Handles double-faced cards with a flip toggle.
- **`cardname`** — inline card name with a 240px hover-preview image. Smart positioning keeps the preview inside the viewport even when the link sits near an edge.
- **`combo`** — up to five cards arranged like a fanned hand, with a hover spread animation.
- **`deck`** — full deck preview loaded from a Hugo data file, with grouped card lists, totals, mana costs, Scryfall links, and an optional breakdown.
- **`match`** — tournament-match callout with round number, both players, deck names + links, and a coloured win/loss/draw chip.
- **`draft`** — draft-summary callout with draft index, set code (linked to Scryfall), deck colours, winrate, and match record.
- **`season`** — season summary with ranks, draft record, win rate, and Arena currency balances.
- **`mastery`** — set mastery progress card with cover art, pass status, and level progress.

Card-backed shortcodes read a local index prepared from [Scryfall bulk data](https://scryfall.com/docs/api/bulk-data). Run the preparation step below before Hugo.

## Requirements

- Hugo **extended** ≥ 0.128
- Python 3.9+ and internet access to prepare the initial bulk snapshot; subsequent builds can use the cached snapshot offline.
- A Hugo theme that exposes CSS custom properties for `--color-accent`, `--color-text`, `--color-text-muted`, `--color-border`, `--color-accent-hover`, `--font-display` (or a theme-side adapter — see "Theming" below)

## Installation

### 1. Add the module to your site's `hugo.toml`

```toml
[module]
  [[module.imports]]
    path = "github.com/jordinebot/hugo-mtg-shortcodes"
```

Initialise modules and fetch:

```sh
hugo mod init github.com/your-username/your-site
hugo mod get -u github.com/jordinebot/hugo-mtg-shortcodes
```

### 2. Wire in the styles and scripts

Two partials need to be included in your theme:

In `layouts/partials/head.html` (or wherever your `<head>` content lives), to load the Mana and Keyrune font CSS:

```go-template
{{ partial "mtg-styles.html" . }}
```

In `layouts/partials/scripts.html` (or your `</body>` scripts block), to load the flip-toggle + cardname-preview positioning JS:

```go-template
{{ partial "mtg-scripts.html" . }}
```

### 3. Pull in the SCSS

Inside your theme's `main.scss`, import the shortcode styles:

```scss
@import "mtg-shortcodes";
```

Hugo's module mounts will make the file resolvable. This single import pulls in all shortcode styles.

## Usage

### `guild`

Render a colour-group name inline; hovering over it shows the corresponding mana symbols:

```md
The {{</* guild "Bant" */>}} shard favours creatures, while {{</* guild "Temur" */>}} combines ferocity and magic.
```

Names are case-insensitive. Supported two-colour guilds are Azorius, Boros, Dimir, Golgari, Gruul, Izzet, Orzhov, Rakdos, Selesnya, and Simic. Supported three-colour groups are Abzan, Bant, Esper, Grixis, Jeskai, Jund, Mardu, Naya, Sultai, and Temur.

### `mana`

Inline mana cost rendering. Pass the cost as a Magic-style brace-delimited string:

```md
A turn-one {{</* mana "{1}{G}" */>}} elf opens many doors.
```

Renders the symbols inline using the [Mana](https://mana.andrewgioia.com/) icon font. Supports tap (`{T}`), untap (`{Q}`), hybrid (`{W/U}`), Phyrexian (`{W/P}`), generic numerics (`{0}`–`{20}`), and the colourless `{C}`.

### `tier`

Render a compact tier-list rating inline with surrounding text:

```md
This card is {{</* tier "S" */>}}, while that one is {{</* tier value="B-" */>}}.
```

Values are case-insensitive. Supported ratings are `S`, `A+`, `A`, `A-`, `B+`, `B`, `B-`, `C+`, `C`, `C-`, `D+`, `D`, `D-`, `F`, and `?`. Plus and minus modifiers render as superscripts and expose the `mtg-tier__modifier--positive` and `mtg-tier__modifier--negative` CSS hooks. Variants of the same letter share a colour inspired by the reference tier list: blue, green, olive, ochre, terracotta, red, and grey respectively.

Override any colour with `--mtg-tier-s`, `--mtg-tier-a`, `--mtg-tier-b`, `--mtg-tier-c`, `--mtg-tier-d`, `--mtg-tier-f`, or `--mtg-tier-unknown`.

### `set`

Inline expansion symbol rendering. Pass a set code from the [Keyrune icon list](https://keyrune.andrewgioia.com/icons.html):

```md
The next draft uses {{</* set "FIN" */>}} Final Fantasy boosters.
```

Set codes are case-insensitive. An optional second argument adds one of Keyrune's rarity colours: `common`, `uncommon`, `rare`, `mythic`, `timeshifted`, or `foil`.

```md
{{</* set "FIN" "mythic" */>}}
{{</* set code="FIN" rarity="mythic" */>}}
```

#### Updating Keyrune

The module vendors a pinned Keyrune release so site builds remain reproducible and work offline. Check whether that release is current with:

```sh
scripts/check-keyrune.sh
```

The local check warns without failing. CI runs it with `--strict`, which fails when a different latest release is confirmed. GitHub is checked first with npm as a fallback; if both services are unavailable, the check warns and passes instead of failing a build for a network outage. Update the stylesheet, WOFF2 font, license, and pinned version together with:

```sh
scripts/update-keyrune.sh 3.20.0
```

For deployment workflows that should use the latest stable GitHub release, run `scripts/update-keyrune.sh --latest` in the checked-out module before invoking Hugo. It skips downloads if the vendored version is current and keeps the vendored assets if the release lookup is unavailable. A failed asset download fails the build rather than installing a partial update. Local builds still use the pinned files by default.

### `set-name`

Render a set symbol followed by its name and code, linked to the corresponding Scryfall set page:

```md
{{</* set-name "TLA" "Avatar, The Last Airbender" */>}}
{{</* set-name code="TLA" name="Avatar, The Last Airbender" */>}}
```

Both forms render as the TLA symbol followed by a link labelled `Avatar, The Last Airbender (TLA)`.

### `card`

Full card preview with image, name (linked to Scryfall), and type line:

```md
{{</* card "Lightning Bolt" */>}}
{{</* card "Hymn to Tourach|fem" */>}} {{/* pin to a specific printing */}}
```

Use `|<set-code>` to lock the set (otherwise the local index selects a printing). Append `|<collector-number>` to select a specific printing within that set, or use the named `set` and `collector_number` parameters. For example, `{{</* card "Card Name|sos|45" */>}}` and `{{</* card name="Card Name" set="sos" collector_number="45" */>}}` select the same printing. For double-faced cards, a flip button appears in the corner of the card art.

### `cardname`

Inline card name reference with a hover preview:

```md
The classic {{</* cardname "Brainstorm" */>}} sees play in cube, legacy, and pauper alike.
{{</* cardname "Tamiyo, Inquisitive Student|mh3" */>}} {{/* specific printing for DFCs */}}
{{</* cardname name="Emeritus of Ideation" set="sos" collector_number="45" */>}} {{/* specific printing within a set */}}
{{</* cardname "Teferi, Time Raveler|war" "Teferi" */>}} {{/* custom visible label */}}
```

The optional second positional argument (or `label` named argument) changes the visible link text while preserving the full card name for lookup and preview. The preview only renders on hover (it's invisible by default). JS automatically nudges it left/right or flips it above/below the link so it always stays inside the viewport.

### `combo`

Up to five cards arranged like a fanned hand:

```md
{{</* combo "Splinter Twin" "Deceiver Exarch" "Pestermite" */>}}
{{</* combo "Goryo's Vengeance|BOK" "Psychic Frog" "Atraxa, Grand Unifier" */>}}
```

Each card name can also include a set code and collector number in `Name|SET|number` format, such as `{{</* combo "Card A|SET|42" "Card B|SET|99" */>}}`.

Hovering a single card lifts it forward and spreads the others aside. Card count is auto-detected — the layout shifts depending on whether you pass 1, 2, 3, 4, or 5 cards.

### `deck`

Deck preview loaded from `data/decks/<id>.yaml`:

```md
{{</* deck "abzan-midrange" */>}}
```

The YAML file is the source of truth for structure and ordering:

```yaml
title: Ari Lax Abzan Midrange
format: Standard
source_url: https://www.mtggoldfish.com/deck/250294
mainboard:
  creatures:
    - qty: 2
      name: Elvish Mystic
    - qty: 4
      name: Sylvan Caryatid
  planeswalkers:
    - qty: 2
      name: Sorin, Solemn Visitor
  instants:
    - qty: 4
      name: Abzan Charm
  sorceries:
    - qty: 4
      name: Thoughtseize
  lands:
    - qty: 3
      name: Forest
sideboard:
  - qty: 1
    name: Duneblast
  - qty: 3
    name: Drown in Sorrow
```

Supported `mainboard` groups are `creatures`, `planeswalkers`, `instants`, `sorceries`, `artifacts`, `enchantments`, `battles`, `lands`, and `other`. `sideboard` can be a flat list, as above, or grouped with the same keys. The shortcode derives mainboard/sideboard totals from the quantities and fetches each card from Scryfall at build time to render mana costs and card links.

Optional shortcode parameters:

```md
{{</* deck "abzan-midrange" title="Custom title" showMana="false" showBreakdown="false" */>}}
```

Use `source_url` or `download_url` in the YAML file (or `sourceUrl` / `downloadUrl` shortcode params) to render action links in the deck header.

### `match`

Tournament-match callout, designed for round-by-round reports:

```md
{{</* match
  round="1"
  player1="Jordi" deck1="Budget Dino Whack" deck1Url="https://www.mtggoldfish.com/articles/budget-magic-100-dino-whack-modern"
  player2="Valentin" deck2="4-Color Omnath Control" deck2Url="https://mtgdecks.net/Modern/omnath-control"
  result="1-2"
*/>}}
```

The `result` is parsed; first number > second renders green ✅, second > first renders red ❌, ties render grey ➖. `player1` defaults to "Me" and `player2` to "Opponent". `deck1Url` / `deck2Url` are optional — without them the deck names render as plain text.

### `season`

Season summary card with optional ranked records, draft statistics, and gem/token balances:

```md
{{</* season
  month="August 2026"
  limited-start="Bronze 2" limited-end="Gold 3"
  drafts="7" wins="22" losses="18"
  gems-start="15405" gems-earned="6600" gems-spent="10500"
*/>}}
```

When `drafts`, `wins`, and `losses` are provided, the card displays all three totals and calculates the win rate as `wins / (wins + losses)`. The draft statistics are optional, so existing season shortcodes remain valid without them.

### `mastery`

Set mastery progress card. The optional `image` parameter names an image resource in the page bundle where the shortcode is used:

```md
{{</* mastery set="FIN" title="Final Fantasy" level="42" max="60" pass="true" image="cover.webp" drafts="8" quick-drafts="2" sealed="1" */>}}
```

The image is rendered above the progress details, followed by the optional event counts. `drafts`, `quick-drafts`, and `sealed` show how many events of each type were played. Draft and Sealed counts appear when any event count is provided; Quick Draft appears only when its count is greater than zero. Other optional parameters are `set` (set code and Scryfall link), `level` (defaults to `0`), `max` (defaults to `60`), `pass` (`true` for Mastery Pass), `ongoing` (`true` for the ongoing indicator), and `title` (defaults to the localized Set Mastery label).

### `draft`

Draft-summary callout, designed for limited reports:

```md
{{</* draft
  index="1"
  set="MKM"
  colors="{R}{W}"
  winrate="57"
  result="4-3"
  seventeenlands="3eea6d72600948eab9cf91dc09c2088e"
*/>}}
```

`index="1"` renders as "Draft 1"; passing `index="Draft 1"` is also fine. `set` is the MTG set code (e.g. `SOS`, `MKM`) — it renders as a Keyrune symbol followed by a badge linking to the set's page on Scryfall. `colors` accepts brace-delimited mana symbols like `{R}{W}` or compact colour strings like `RW`. `winrate` can include `%` or omit it. `result`, `matches`, and `record` are accepted aliases for the match record. `seventeenlands` accepts either the 17Lands event ID or a full 17Lands URL and renders external Draft, Picks, Pool, Deck, and Details links. `17lands`, `17landsId`, and `seventeenlandsId` are also accepted aliases. The visible labels use Hugo i18n keys prefixed with `mtg_draft_`, so sites can override them in their own `i18n` files.

## Theming

The SCSS uses CSS custom properties with sensible fallbacks. Out of the box it expects your theme to define:

| Custom property        | Used for                               |
| ---------------------- | -------------------------------------- |
| `--color-accent`       | Cardname link colour, focus rings      |
| `--color-accent-hover` | Hovered cardname link                  |
| `--color-text`         | Card name and figcaption text          |
| `--color-text-muted`   | Match draws, deck text                 |
| `--color-border`       | Flip button border, match dividers     |
| `--font-display`       | Match round heading, error placeholder |

If your theme uses different names (e.g. Leyline uses `--ink`, `--ink-muted`, `--accent`, `--border`), add a tiny adapter to your `main.scss`:

```scss
:root {
  --color-text: var(--ink);
  --color-text-muted: var(--ink-subtle);
  --color-accent: var(--accent);
  --color-accent-hover: var(--accent);
  --color-border: var(--border);
  --font-display: var(--font-sans);
}
```

That's all — the shortcodes will inherit your theme's palette without any further work.

## Credits

- Card data: [Scryfall API](https://scryfall.com/docs/api)
- Mana symbols: [Mana icon font](https://mana.andrewgioia.com/) by Andrew Gioia (licensed separately under the [SIL Open Font License](https://github.com/andrewgioia/mana/blob/master/LICENSE-OFL.txt))
- Set symbols: [Keyrune icon font](https://keyrune.andrewgioia.com/) by Andrew Gioia (licensed separately; see `static/keyrune/LICENSE.md`)

Magic: The Gathering and its mana symbols are trademarks of Wizards of the Coast LLC. This module is an independent project and is not affiliated with, endorsed by, or sponsored by Wizards of the Coast.

## Support

If you found this module useful and want to support my work, you can buy me a coffee:

<a href='https://ko-fi.com/Y8Y2XXO66' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi6.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## License

[MIT](LICENSE).

## Offline Scryfall data (required before building)

Install Python 3.9+ and prepare a local index before running Hugo:

```sh
python3 ../hugo-mtg-shortcodes/scripts/prepare-scryfall.py --output data/scryfall.json
hugo
```

Bolt the Bird and Leyline run this automatically through `npm run build` and
`npm run serve`; their Actions workflows prepare and cache the index as well.
Ignore the generated `data/scryfall.json` in Git. Restart the preparation command
to refresh data during a long-running development server session.

The script combines Default Cards (for set-specific printings, face names and
alternate flavor names) with Oracle Cards (for Scryfall’s recognizable default
printing for each card). Unqualified names use Oracle Cards; `|set-code` and
`|set-code|collector-number` lookups continue to use the requested printing
from Default Cards. The parser supports
compressed JSONL and the legacy JSON array. The processed snapshot lives in `~/.cache/hugo-mtg-scryfall-v1`, shared by local
sites. GitHub caches are separate per repository. Fresh snapshots are reused for
24 hours without network access. After that, one metadata request checks for an
update; the manifest checks both bulk files together, and unchanged files do not
need downloading. `--refresh` forces rebuilding and
`--cache-dir PATH` (or `SCRYFALL_CACHE_DIR`) selects another cache directory.

On HTTP errors (including 429), preparation reports the status and response body,
does not retry, and uses the last valid snapshot with a warning. Without a valid
snapshot it fails before Hugo starts. Snapshot writes are atomic. Hugo itself
never requests the card API; card images still load from Scryfall in the browser.

Lookups use exact names (case-insensitive, trimmed), including individual face
names. Correct misspellings previously accepted by fuzzy API searches. A missing
name or set produces a warning with the lookup key and snapshot date; there is no
online fallback. Without a set, the default display printing follows Scryfall’s Oracle Cards
selection. Use `|set-code` to select a set explicitly, or
`|set-code|collector-number` to select one printing within that set. Named
`set` and `collector_number` parameters provide the same selection.

Run offline regression tests with:

```sh
python3 -m unittest discover -s tests
```
