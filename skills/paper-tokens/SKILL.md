---
name: paper-tokens
description: Create your design tokens in a Paper file from your own source of truth, and bind values to them. Use when a file's Theme panel is empty or incomplete, or for "set up tokens", "create the tokens in paper", "paper tokens". Do NOT use to audit bound values across a file, that is the `paper-designer` agent's audit mode. Do NOT use to change token values, they are edited at the source. Documentation sections cede to `paper-docs`.
---

# Tokens in Paper

![How it works: compare your source with the file. Matching tokens are left alone, different ones are asked about, missing ones are created. Then layers are bound](../../images/how-paper-tokens-works.png)

A new Paper file that is not a clone starts with an empty Theme panel. This skill fills it from
your source of truth and defines how values bind to it, so that changing a token changes the
design.

Read `paper.config.md` first (project root, then `~/.claude/`). This skill uses
`SOURCE_OF_TRUTH`, `TOKEN_PREFIX`, `LINE_HEIGHT_PAIR`, `TYPE_WEIGHT` and `THEMES`.

## 1. Read the source, now

Read the values from `SOURCE_OF_TRUTH` every time. Do not work from a table saved in a skill or a
config: a cached copy drifts, and one shipped with a gradient stop missing.

- **A file in a repo:** use the latest pushed version, not the working tree.
  `git fetch origin`, then `git show origin/main:<path>`.
- **A design library:** read it through its own MCP server or an export.
- **Unreachable:** ask the user for the values, or say the set is unverified. Never report
  success on values you could not check.

## 2. Check what the file already has

Run `get_tokens` before creating anything. Paper allows two tokens with the same name, so nothing
will stop you from creating a duplicate.

If tokens exist, compare them with the source and report three lists: matching, different,
missing. Create the missing ones. Ask before changing or deleting any that exist.

## 3. Agree the set

Show the user the list, grouped by type with counts, before creating it. Mirror the source's
names: do not invent a second vocabulary. If names have to change to fit Paper, show the mapping.

- Names must start with `--` and use letters, numbers, `-` and `_`.
- Types: `breakpoint`, `color`, `container`, `fontFamily`, `fontSize`, `fontWeight`,
  `letterSpacing`, `lineHeight`, `opacity`, `radius`, `spacing`.
- **No type for shadows or gradients.** Shadows stay literal. A gradient is bound through its
  stops, so make sure every stop has a colour token.
- A token can alias another with `var(--other-token)`. Use it if your source separates palette
  from semantic tokens.
- Create each size together with its paired line height.
- Confirm each font with `get_font_family_info`. The name in your code and the name installed on
  the machine can differ, and the wrong one falls back to a system font without an error.
- Create only the themes you were asked for. If a theme is missing, leave its surfaces literal and
  say so, rather than forcing a light token onto a dark surface.

## 4. Create and verify

- `create_tokens` in batches of about 10. Larger batches have failed. Results come back per entry:
  read them, because one error does not stop the rest.
- Order matters in the Theme panel: semantic colours before palette, and sizes from small to
  large.
- Computed colours such as `color-mix()` may not survive as token values. Read them back, and use
  the resolved literal if they did not.
- Run `get_tokens` at the end and compare the count per type with the agreed list.

## 5. Bind

Creating tokens is half the job. A correct literal is not a bound value: the panel shows a raw
number and changing the token changes nothing.

```
fontSize:      "var(--text-body)"
lineHeight:    "var(--leading-body)"       always the paired token
fontFamily:    "var(--font-sans)"
fontWeight:    "var(--font-weight-regular)"
color:         "var(--color-text-high)"
borderRadius:  "var(--radius-md)"
```

- **Read each text node first.** `update_styles` can drop related properties you did not name, and
  `letterSpacing` is the one that disappears unnoticed.
- **Bind by role, not by size.** Navigation, body copy and a card subtitle can share a size and
  need different treatment. Group nodes by what they are.
- **Do not bind to the nearest value.** A tint or an off-scale size with no token stays literal and
  goes in the report.

Binding here is wrong for three things: line heights that are part of a mechanism (absolute offsets
inside a clipped column), schematic illustrations of the UI, and brand lettering in a second
family.

## Report

Tokens created per type and verified, tokens that already existed and what you did about them,
values left literal and why, and whether the source could be read. Say whether existing nodes were
bound: creating the set does not bind them.
