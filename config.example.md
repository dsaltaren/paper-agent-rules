# Configuration example

The agent has four settings. Everything else in it is method that works anywhere.
This file shows a filled-in example and explains why each one exists.

## The four settings

```
ICON_SET         Lucide
TYPE_WEIGHT      400
SOURCE_OF_TRUTH  the Figma library
TOKEN_PREFIX     --color-  --text-  --leading-  --radius-  --space-
```

### `ICON_SET`

One icon library, named explicitly. The rule that depends on it is not "use nice icons",
it is **never draw a path from memory**.

An invented `<path d="...">` has the right silhouette and the wrong geometry. It passes a
glance and fails at 2x, on a large screen, or next to a real icon from the set. This
happened twice in the source project before the rule was written.

The reliable move is to clone an icon node already present in the file with
`x-paper-clone`, or paste the exact markup from the library. If you cannot get the true
source, ask instead of approximating.

### `TYPE_WEIGHT`

The single weight allowed on the base family. If your system uses several, replace the
constraint with your own and **keep the sweep**: the value of the rule is the explicit
check with `find_nodes` on `fontWeight`, not the number.

Why it is a hard rule and not a preference: hierarchy built with weight collapses the
moment someone uses a family that renders weights differently. Hierarchy built with size
and colour survives.

### `SOURCE_OF_TRUTH`

Where token *values* are edited. Paper consumes tokens; it never patches them.

If someone changes `--color-accent` inside Paper to fix one screen, the design file and
the library disagree, and the next person to sync overwrites the fix without knowing it
existed. Change it at the source, let it flow.

### `TOKEN_PREFIX`

Your naming convention, so the agent can pair a size token with its line-height partner.

**This pairing is the part people skip and regret.** A bound `fontSize` next to a literal
`lineHeight` looks correct in the file and is broken in the system: change the type scale
and the leading stays put, so every text block drifts.

Name them as pairs from the start:

```
--text-body        14px      →  --leading-body        20px
--text-heading-md  24px      →  --leading-heading-md  32px
--text-display     64px      →  --leading-display     64px
```

The agent checks this before reporting a styling pass complete.

## A worked example: a small token set

This is the shape of a set that covers a product UI without inventing tokens nobody uses.
Adapt the values; keep the roles.

```
# Text colour, by role, not by value
--color-high            #FFFFFF     primary text on dark
--color-mid             #A3A3A3     secondary text on dark
--color-low             #737373     labels, tertiary
--color-inverse         #171717     primary text on light

# Surfaces, named by what they are, not by their lightness
--color-background-browse   #212121   browsing ground
--color-background-raised   #2C2C2C   cards, inactive tabs
--color-background-canvas   #FFFFFF   working surfaces
--color-background-tray     #E5E5E5   trays, secondary buttons

# Borders
--color-border-chrome   #D4D4D4     header borders, outlines
--color-border-hairline #F0F0F0     internal section borders

# One accent that carries meaning, used sparingly
--color-send            #3A7DFF     the only blue in the product

# Type, always in pairs
--text-meta      12px   →  --leading-meta      16px
--text-ui        13px   →  --leading-ui        18px
--text-body      14px   →  --leading-body      20px
--text-heading   32px   →  --leading-heading   40px

--font-weight-regular   400

# Radius and spacing
--radius-md      8px     everything interactive
--radius-lg     12px     containers and trays
--space-1        4px
--space-2        8px
--space-3       12px
```

Two things worth copying regardless of your values:

**Name by role, not by value bucket.** "Everything at 16px" is not a role. Nav labels, body
copy and a card subtitle can share a size and still want different treatment. Group nodes by
what they *are*, then bind. A find-and-replace across a size bucket produces a file that
validates and reads wrong.

**Give the chrome greys real tokens.** In the source project, the greys used for trays,
hairlines and borders were left as literals because "they are just chrome". Every one of them
had to be found and rebound later, across files. If a value appears twice, it is a token.
