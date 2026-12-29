# paper-agent-rules

Claude Code agents and skills for designing in [Paper](https://app.paper.design) with your own
design system, and the rules behind them.

They read a design file, build and edit screens, bind values to tokens, document components and
flows, audit for drift, and refuse to do the specific things that have broken files before.

**Most of the rules exist because a mistake cost a broken file or a lost afternoon.** That is
the actual point of this repo. The agents are a delivery mechanism for the rules.

![A screen falls apart with one touch because nothing is connected. Rebuilt by the agent, it takes the same touch and holds](images/it-holds.gif)

---

## What is in it

![Two agents, one decides and one applies. Four skills. And paper.config.md, the one file that is yours](images/whole-set.gif)

Six pieces. Select one to open its page.

<br>

<table>
<tr>
<td width="50%" valign="top">
<br>
<a href="agents/paper-designer.md"><img src="images/paper-designer.gif" alt="paper-designer: the agent moves across screens, stops where nobody decided something, asks, and finishes a screen that looks like yours"></a>
<br><br>
<strong><a href="agents/paper-designer.md">paper-designer</a></strong> · Agent<br>
Designs, prototypes and audits. Fixes what the system answers, and leaves the rest for you to decide.
<br><br>
</td>
<td width="50%" valign="top">
<br>
<a href="agents/paper-hands.md"><img src="images/paper-hands.gif" alt="paper-hands: the agent repeats one decided change on twelve screens and counts them, 12 of 12"></a>
<br><br>
<strong><a href="agents/paper-hands.md">paper-hands</a></strong> · Agent<br>
Applies changes that are already decided, on a cheaper model. If a value is missing, it stops.
<br><br>
</td>
</tr>
</table>

<br>

<table>
<tr>
<td width="50%" valign="top">
<br>
<a href="skills/paper-design/SKILL.md"><img src="images/paper-design.gif" alt="paper-design: the agent copies your file, places your components one by one and keeps your tokens"></a>
<br><br>
<strong><a href="skills/paper-design/SKILL.md">paper-design</a></strong> · Skill<br>
Starts a new screen from a clone of your master file, and takes it to code.
<br><br>
</td>
<td width="50%" valign="top">
<br>
<a href="skills/paper-tokens/SKILL.md"><img src="images/paper-tokens.gif" alt="paper-tokens: the values fill an empty set, then the accent color goes from theme.css to the Theme panel"></a>
<br><br>
<strong><a href="skills/paper-tokens/SKILL.md">paper-tokens</a></strong> · Skill<br>
Compares your tokens with the file, creates the missing ones and binds values to them.
<br><br>
</td>
</tr>
</table>

<br>

<table>
<tr>
<td width="50%" valign="top">
<br>
<a href="skills/paper-docs/SKILL.md"><img src="images/paper-docs.gif" alt="paper-docs: a pattern gets its entry: every state drawn, then its rules, tokens and components"></a>
<br><br>
<strong><a href="skills/paper-docs/SKILL.md">paper-docs</a></strong> · Skill<br>
Documents tokens, components and patterns with live specimens.
<br><br>
</td>
<td width="50%" valign="top">
<br>
<a href="skills/paper-flows/SKILL.md"><img src="images/paper-flows.gif" alt="paper-flows: the screens of a flow come out in order. The last one is an empty frame that says Not decided"></a>
<br><br>
<strong><a href="skills/paper-flows/SKILL.md">paper-flows</a></strong> · Skill<br>
Documents a user flow beside its real screens.
<br><br>
</td>
</tr>
</table>

## Install

Requires [Claude Code](https://claude.com/claude-code) and the Paper MCP server.

```bash
git clone https://github.com/dsaltaren/paper-agent-rules
cd paper-agent-rules
mkdir -p ~/.claude/agents ~/.claude/skills
cp -i agents/*.md ~/.claude/agents/
cp -Ri skills/* ~/.claude/skills/
cp -i config.example.md ~/.claude/paper.config.md
```

`-i` asks before replacing anything you already have with the same name.

Then edit `~/.claude/paper.config.md`. The example describes a made-up product, so replace its
values with yours: icon library, type weights, where your tokens live, your master file. To use
different settings in one project, put a `paper.config.md` in its root. Each setting is explained in
[`config.example.md`](config.example.md).

Say "paper designer", share an `app.paper.design` URL, or ask for what you need: "set up tokens",
"document this flow", "variations of the settings screen".

**Updating from the first version?** The four settings used to live at the top of
`paper-designer.md`. Move your values to `paper.config.md` before replacing the agent.
`TOKEN_PREFIX` no longer covers line heights: that is `LINE_HEIGHT_PAIR`.

---

## Decide, then execute

![You decide a change once. paper-hands repeats it on twelve screens](images/decide-once.gif)

Designing a screen takes judgement. Applying a decided change to forty nodes does not. So there are
two agents:

- **`paper-designer`** chooses: layout, hierarchy, which token, what is a defect.
- **`paper-hands`** applies: exact nodes, exact values, no opinions. If a value is missing it stops
  and asks.

**What separates them is a closed brief:** 5 to 10 lines someone could execute without asking
anything. If you cannot write it without still deciding, it is not ready to hand off.

The split also keeps context small. The executor's screenshots stay in its own session, and only the
result comes back.

---

## The rules

Most are here because of something specific that went wrong.

### Never draw an icon path from memory

![An agent draws a bell from memory. The line misses the outline of the real icon](images/from-memory.gif)

Invented glyphs shipped twice. A path written from memory has the right silhouette and the
wrong geometry: the curve is off, the stroke does not align to the grid. Fine at a glance,
visibly wrong at 2x or next to a real icon.

Duplicate the icon node already in the file, or paste the real markup. If you cannot get the true
source, ask instead of approximating.

### `update_styles` overwrites siblings you did not name

Writing `fontFamily` and `fontWeight` onto a text node silently drops its `letterSpacing`.
The tracking is invisible in a 1x screenshot, so it disappears and nobody notices for weeks.

Read the node first. Carry every property you are not deliberately changing.

### Never modify originals

![A copy lifts off the file. The original stays where it was](images/start-from-a-copy.gif)

Duplicate first, edit the copy, and only touch ids from the duplication map. Originals
surviving a session untouched is a success metric, not a nicety.

### Verify `artboardId` before batch edits

Node id prefixes do not track artboard membership. Read the `artboardId` that `find_nodes`
returns before applying to many nodes, or you will edit the wrong screen with complete
confidence. I have done this.

### Use the tokens that exist, never invent a parallel set

![Two identical cards. The radius token changes: the bound card follows and the typed one stays behind](images/bound-or-typed.gif)

Read the token set before creating anything. If a value already has a token, bind to it under
its existing name, even if you would have named it differently.

Creating `--color-surface-1` next to an existing `--color-background-raised` gives you two
names for one decision, and the file silently splits in two. Everything looks correct and
nothing is connected.

Only create a token when the value genuinely has no home in the set, and say so when you do.

### Bind `fontSize` together with its line-height token

A bound size next to a literal leading looks correct in the file and is broken in the system:
change the type scale and the leading stays put, so every text block drifts.

### Group by role, not by value

"Everything at 16px" is not a role. Nav labels, body copy and a card subtitle can share a size
and still want different treatment. A find-and-replace across a size bucket produces a file
that validates and reads wrong.

### Off-system weight is a defect, not a finding

Fix it in the same pass without asking. Do not report it as "pending a decision": there is no
decision, the library defines the weight. This rule exists because the problem was spotted,
correctly identified, and then left in place.

### Stop at the first failure

A write that "succeeds" without applying means the session is out of sync. The fix is
reloading, not a fourth attempt. One manual step beats three automatic retries.

### Capture the smallest node that answers the question

![Average size: full artboard 400 to 614 KB, a section 80 KB, a single card 35 KB, the value read 0.9 KB](images/what-a-look-costs.gif)

Screenshots are the single largest cost in a Paper session, and the expensive part is not how
many you take, it is how big the thing you capture is.

| What you capture | Average |
|---|---|
| Full artboard | 400-614 KB |
| A section | ~80 KB |
| A single card | 35 KB |

Verify values by reading them (`get_computed_styles`, ~900 B) rather than looking at them
(`get_screenshot`, ~112 KB). A screenshot cannot tell you a hex is exactly `#2C2C2C`.

Pictures are for judgement a number cannot give you: composition, hierarchy, legibility.

I measured this across 853 sessions and got it wrong twice before landing on the rule.
The numbers and the wrong turns are in [`MEASURING.md`](MEASURING.md).

### Review markers stay outside the screen

![A Review pill moves from the screen to the space beside it, with a note: the copy on this screen is made up](images/review-marker.gif)

Invented copy or data needs a flag, but a "Review" pill drawn inside a screen reads as UI, and
people take it for a bug or a real tag. It goes in a note beside the artboard.

This one was broken five times. If you brief another agent, say where the marker goes.

### Bind every stop of a gradient

Paper has no gradient token type, so a gradient is bound through its stops. The usual failure is
binding the one that matches a token and leaving the others raw. It looks right and is only partly
connected.

### Read the source, not a copy of it

A token table saved inside a skill is a cache, and caches drift: mine shipped with a gradient stop
missing. Read the values from where they are edited, every
time, and say so when you cannot.

### Copy is a label plus a fact

UI copy names the thing and says what it does. Cut every clause after a comma that adds no
information. Headings are the action the user is taking, not a slogan about the product.

The trap is over-cutting: trimming the tail is right, deleting the whole explanation leaves
bare labels that teach nothing.

The full list, with the reasoning, is in [`agents/paper-designer.md`](agents/paper-designer.md).

---

## What I hope to learn

This comes from one design system, one product, one way of working. That is its main
limitation, and I would rather find out where it breaks than assume it generalises.

Genuine questions:

1. **Does the single-weight rule survive a system with several weights?** My hierarchy rule
   leans on size and colour because the library defines one weight. I do not know whether the
   underlying idea, that weight is a fragile hierarchy tool, holds elsewhere.

2. **Has anyone found a way to verify layout without images?** Computed styles cover values.
   Composition and legibility still need eyes, and eyes are expensive. This feels unsolved
   rather than solved-and-I-am-missing-it.

3. **What rule is missing?** The ones here map exactly to my own mistakes. Yours will be
   different.

---

## Contributing

If a rule here is wrong for your system, or one is missing, open a PR or an issue.

**One format request:** submit rules as **the rule plus the failure that caused it.**

```
Rule:    Never X.
Because: Y happened, and it cost Z.
```

A rule without its reason gets ignored the first time it is inconvenient. A rule with a scar
attached survives. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## About

These rules come from building one product's design system in Paper, which is also why they are
opinionated in the places they are.

I direct the design work behind them, and [Jona Flores](https://github.com/JonaFlores), a designer
on my team, and I built this way of working together.

MIT licensed. Use it, fork it, tell me what broke.
