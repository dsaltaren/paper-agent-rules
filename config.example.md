# Paper config

Everything specific to your design system goes here. The agents and skills are method, and read
this file at the start of each session.

**To use it:** copy this file to `paper.config.md` in your project root, or to
`~/.claude/paper.config.md` to use it everywhere. The project copy wins. Then replace the example
values, which describe a made-up product.

Leave a setting empty to turn off the rules that depend on it. If your project is public, check
that you want its file ids and links in the repo before committing your copy.

## Core settings

```
ICON_SET          Lucide
BANNED_ICONS      sparkles, wand
TYPE_WEIGHT       400
SOURCE_OF_TRUTH   src/styles/tokens.css, on main
TOKEN_PREFIX      --color-  --text-  --leading-  --font-  --radius-  --spacing-
LINE_HEIGHT_PAIR  --text-<name>  →  --leading-<name>
SPACING_GRID      4px
```

| Setting | What it controls |
|---|---|
| `ICON_SET` | The one icon library. Paths are never drawn from memory. |
| `BANNED_ICONS` | Icons you do not want even if the library has them. The example bans the usual "AI" glyphs, which say nothing about what a button does. |
| `TYPE_WEIGHT` | The weight or weights allowed on the base family. |
| `SOURCE_OF_TRUTH` | Where token values are edited: a file in a repo, or a design library. Paper consumes them. |
| `TOKEN_PREFIX` | Your naming convention. |
| `LINE_HEIGHT_PAIR` | How a size token finds its line height. |
| `SPACING_GRID` | The base step for spacing. |

## Your files and sources

```
MASTER_FILE       <name>, <file id from its Paper URL>
CODE_REPO         <path or URL>, components in src/components
COMPONENT_SPEC    docs/components/<component>.md
TRACKER           <issue tracker and project>
```

| Setting | What it controls | If empty |
|---|---|---|
| `MASTER_FILE` | The Paper file new designs are cloned from. Never written to. | `paper-design` asks what to start from. |
| `CODE_REPO` | The code that settles which token an element uses. | Audits settle against `SOURCE_OF_TRUTH`. |
| `COMPONENT_SPEC` | Where each component's rules are written. | The Paper file is the only spec. |
| `TRACKER` | Where flow steps and gaps can point to. | Steps cite the file or the brief. |

## Output

```
THEMES            light, dark (light first)
SCREEN_SIZES      desktop 1440x900, mobile 390x844
FILE_LANGUAGE     English
COPY_STYLE        sentence case
FILE_PAGES        Cover, References, Exploration, Flows, Handoff, Playground
```

`FILE_PAGES` is the page list for a new design file, in order. A useful split is: approved screens
only in Handoff, loose tests only in Playground, so nobody builds from an experiment.

### `DOC_STYLE`

Colours and sizes for documentation prose, notes and wires. Kept apart from product tokens on
purpose: documentation should not reflow when the product's type scale changes.

| Role | On a light canvas | On a dark canvas |
|---|---|---|
| Note and card surface | `#F7F7F7` | `#2A2A2A` |
| Card border | `#D6D6D6` | `#4A4A4A` |
| Prose | `#222222` | `#F2F2F2` |
| Captions | `#666666` | `#A8A8A8` |
| Wires | `#999999` | `#999999` |

Prose 14px on 22px, captions 12px on 16px.

## Why these settings exist

### Never draw an icon from memory

An invented `<path d="...">` has the right silhouette and the wrong geometry. It passes a glance
and fails at 2x or next to a real icon. Duplicate an icon already in the file, or paste the exact
markup from the library.

### Weight is a sweep, not a number

If your system uses several weights, list them. The value of the rule is the explicit check with
`find_nodes` on `fontWeight`, not the 400.

### Values are edited at the source

If someone changes `--color-accent` inside Paper to fix one screen, the file and the library
disagree, and the next sync overwrites the fix without anyone knowing it existed.

### Size and line height travel together

This is the part people skip and regret. A bound `fontSize` next to a literal `lineHeight` looks
correct and is broken: change the scale and the leading stays put.

```
--text-body        14px      →  --leading-body        20px
--text-heading     24px      →  --leading-heading     32px
--text-display     48px      →  --leading-display     52px
```

## A small token set

The shape of a set that covers a product UI. This is an example of what `SOURCE_OF_TRUTH` could
hold, not something the agents read from here. Change the values, keep the roles.

```
# Text, by role
--color-text-high         #1A1A1A     primary
--color-text-mid          #666666     secondary
--color-text-low          #999999     tertiary
--color-text-inverse      #FFFFFF     on dark surfaces

# Surfaces, named by what they are
--color-surface-page      #FFFFFF
--color-surface-panel     #F7F7F7
--color-surface-raised    #FFFFFF
--color-surface-field     #EEEEEE

# Borders
--color-border-strong     #CCCCCC
--color-border-subtle     #E6E6E6

# One accent that carries meaning
--color-accent            #2E7D5B

# Type, always in pairs
--text-caption   12px   →  --leading-caption   16px
--text-body      14px   →  --leading-body      20px
--text-heading   24px   →  --leading-heading   32px

--font-weight-regular   400

# Radius and spacing
--radius-md      8px
--radius-lg     12px
--spacing-1      4px
--spacing-2      8px
--spacing-3     12px
```

**Name by role, not by value.** "Everything at 16px" is not a role. A find-and-replace across a
size produces a file that validates and reads wrong.

**Give the quiet greys real tokens.** Trays, hairlines and borders get left as literals because
they are "just chrome", and then have to be found and rebound one by one. If a value appears
twice, it is a token.
