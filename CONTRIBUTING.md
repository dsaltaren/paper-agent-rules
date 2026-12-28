# Contributing

The valuable part of this repo is not the agents. It is that the rules carry the failure that
caused them.

## The format

Submit rules as **the rule plus the scar**:

```
Rule:    Never freehand an icon path from memory.
Because: Two invented glyphs shipped. They have the right silhouette and the
         wrong geometry: fine at a glance, visibly wrong at 2x.
Fix:     Duplicate the icon node already in the file, or paste the real markup.
```

A rule without its reason gets ignored the first time following it is inconvenient. A rule
with a scar attached survives, because the reader can tell it is not a preference.

If you cannot name the failure, the rule is probably a preference. That is fine, but say so:
preferences belong in your own copy, not in the shared method.

## What fits here

- **A rule that generalises.** Something that would bite anyone designing in Paper with an
  agent, not just your system.
- **A correction.** If a rule here is wrong, or wrong outside my setup, say so with what you
  observed.
- **A measurement.** The screenshot rule exists because I measured 853 sessions. If you
  measure something that contradicts it, that is the most useful PR you can send.

## What does not fit

- Your token values, colours or type scale. Those go in your own config.
- Rules specific to one company's design system.
- Style preferences with no failure behind them.

## Configuration versus method

Before proposing a rule, check whether it is really a setting. If the answer differs from one
design system to another (which icons, which weights, where tokens live, how pages are named), it
belongs in [`config.example.md`](config.example.md), and the rule should refer to the setting by
name.

If a rule assumes something that should be configurable, that is a bug worth
reporting. I have probably baked in an assumption from my own system without noticing.

## Practical notes

- One rule per PR keeps the discussion useful.
- Edit the agent or skill directly. If a rule appears in both agents, change both: each one has to
  work on its own.
- No need to match my writing style, but keep the reason concrete. "It is cleaner" is not a
  reason. "It broke and here is how" is.
