# paper-agent-rules

A Claude Code agent that designs in [Paper](https://app.paper.design), and the rules behind it.

Every rule in this agent exists because a specific mistake cost a broken file or a lost
afternoon. The agent is the easy part. The rules are the part worth reading.

---

## What I learned

I design a product UI in Paper with Claude Code. After a few months I noticed my credit spend
was much higher than expected, and I had no idea why. So I measured it: **853 sessions, 866 MB
of transcripts, 32,698 API calls.**

Three findings, in order of how wrong I was about them.

### 1. Generating is free. Context is not.

| | |
|---|---|
| Input tokens | **10,301 million** |
| Output tokens | 12.8 million |
| Ratio | **840 : 1** |

What the model *writes* is 0.05% of the bill. I had been optimising the wrong half.

### 2. Screenshots were 97.6% of it

Breaking down tool results by the tool that produced them:

| Tool | Total bytes | Calls | Average |
|---|---|---|---|
| **`get_screenshot`** | **38,001,612** | 339 | **112,099 B** |
| `write_html` | 935,514 | 271 | 3,452 B |
| `get_jsx` | 491,421 | 107 | 4,592 B |
| `duplicate_nodes` | 358,681 | 91 | 3,941 B |
| `get_children` | 243,541 | 264 | 922 B |

I had suspected the mutation tools. They were wrong by two orders of magnitude.

And it compounds: **every screenshot is re-sent on every later call in the session.** A picture
taken at message 10 is paid for again at 11, 12, and all the rest. In my worst session the
context grew from 22K tokens to 995K — the last 10% of calls ran at 40x the starting cost.

### 3. The thing I got wrong twice

My first fix was "stop using `scale: 2`". 302 calls had requested it. Seemed obvious.

Then I measured bytes per call:

| | Screenshots | Average |
|---|---|---|
| `scale: 1` | 103 | **201,503 B** |
| `scale: 2` | 63 | **35,081 B** |

The `scale: 2` shots were *cheaper*. They were close-ups of small components; the `scale: 1`
shots were whole 1512-wide artboards.

**What drives the cost is the size of the node, not the scale factor.**

| What you capture | Average |
|---|---|
| Full artboard | **400-614 KB** |
| A section | ~80 KB |
| A single card | **35 KB** |

In one session, three full artboards accounted for **11.1 MB of 21.8 MB**. One was captured 15
times. The cleanest evidence: a node shot **25 times** cost 1.5 MB, while another shot **19
times** cost 4.7 MB. Fewer captures, three times the cost.

---

## How I fixed it

The rule is not "take fewer screenshots". It is **capture the smallest node that answers the
question**, and verify values by reading them rather than looking at them:

| Tool | Average result |
|---|---|
| `get_computed_styles` | ~900 B |
| `get_jsx` | ~4.6 KB |
| `get_screenshot` | ~112 KB |

A screenshot cannot tell you a hex is exactly `#2C2C2C`. Computed styles can, for 1/125th of
the cost. Pictures are for judgement a number cannot give you: composition, hierarchy,
legibility, whether two things read as a pair.

The other rules in the agent came the same way — from something breaking:

- **Never draw an icon path from memory.** Invented glyphs shipped twice. They have the right
  silhouette and the wrong geometry: fine at a glance, wrong at any real size.
- **`update_styles` overwrites siblings you did not name.** Writing `fontFamily` silently drops
  `letterSpacing`. Read the node first, carry what you are not changing.
- **Never modify originals.** Duplicate first, edit the copy. Originals surviving a session
  untouched is a success metric, not a nicety.
- **Verify `artboardId` before batch edits.** Node id prefixes do not track artboard membership.
  I have confidently edited the wrong screen.
- **Bind `fontSize` together with its line-height token.** A bound size next to a literal
  leading looks right and breaks the moment the scale changes.
- **Stop at the first failure.** A write that "succeeds" without applying means the session is
  out of sync. The fix is reloading, not a fourth attempt.
- **Group by role, not by value.** "Everything at 16px" is not a role. A find-and-replace
  across a size bucket produces a file that validates and reads wrong.

Full list, with the reasoning, in [`agents/paper-designer.md`](agents/paper-designer.md).

---

## Using it

**Requirements:** [Claude Code](https://claude.com/claude-code) and the Paper MCP server.

```bash
git clone https://github.com/dsaltaren/paper-agent-rules
cp paper-agent-rules/agents/paper-designer.md ~/.claude/agents/
```

Then open the file and fill in the four settings at the top:

| Setting | What it controls |
|---|---|
| `ICON_SET` | Your icon library. The rule is never to draw paths by hand. |
| `TYPE_WEIGHT` | The weight allowed on the base family. |
| `SOURCE_OF_TRUTH` | Where token values are edited (Paper consumes, never patches). |
| `TOKEN_PREFIX` | Your naming convention, so sizes pair with line heights. |

Everything else is method and works as-is. See [`config.example.md`](config.example.md) for a
filled-in example and the reasoning behind the token pairing convention.

Invoke it with "paper designer", by sharing an `app.paper.design` URL, or let it trigger on its
own when you work in a Paper file.

---

## What I hope to learn

This method comes from one design system, one product, one way of working. That is its main
limitation, and I would rather find out where it breaks than assume it generalises.

Genuine questions, not rhetorical ones:

1. **Does the single-weight rule survive a system with several weights?** My hierarchy rule
   leans on size and colour because the library defines one weight. I do not know whether the
   underlying idea — that weight is a fragile hierarchy tool — holds elsewhere.

2. **Has anyone found a way to verify layout without images?** Computed styles cover values.
   Composition and legibility still need eyes, and eyes are expensive. This feels like an
   unsolved problem rather than a solved one I am missing.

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
attached survives. That is the whole reason this agent works: it is not a style guide, it is a
list of things that already went wrong.

---

## About

I design [MITO](https://mito.ai), an AI video tool. These rules come from building its design
system in Paper — which is also why they are opinionated in the places they are.

MIT licensed. Use it, fork it, tell me what broke.
