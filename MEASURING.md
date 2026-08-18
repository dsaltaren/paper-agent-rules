# Measuring what a design session actually costs

Background for the "capture the smallest node" rule in the agent. Not required reading to use
it, but it explains why the rule is phrased the way it is, and it shows the two wrong turns I
took getting there.

## The setup

My Claude Code spend was much higher than expected and I had no way to see why. There is no
cost telemetry in Claude Code: `~/.claude/telemetry/` only holds failed upload events. The
only real ledger is the `message.usage` field inside the session transcripts.

So I parsed them: **853 sessions, 866 MB, 32,698 API calls.**

## Finding 1: generating is nearly free

| | |
|---|---|
| Input tokens (cache read) | **10,301 million** |
| Output tokens | 12.8 million |
| Ratio | **840 : 1** |

What the model writes is 0.05% of the bill. The cost is context size, and context is re-sent
in full on every call. I had been thinking about the wrong half of the system.

## Finding 2: it was almost entirely screenshots

Transcript bytes by line type, consistent across every large session:

| Line type | Share |
|---|---|
| `user` (tool results) | **86.4%** |
| `assistant` | 6.7% |
| attachments | 5.9% |

And within tool results, attributed to the tool that produced them:

| Tool | Total bytes | Calls | Average |
|---|---|---|---|
| **`get_screenshot`** | **38,001,612** | 339 | **112,099 B** |
| `write_html` | 935,514 | 271 | 3,452 B |
| `get_jsx` | 491,421 | 107 | 4,592 B |
| `duplicate_nodes` | 358,681 | 91 | 3,941 B |
| `find_nodes` | 286,497 | 115 | 2,491 B |
| `get_children` | 243,541 | 264 | 922 B |

**97.6% of tool-result bytes were screenshots.** I had suspected the mutation tools. They were
wrong by two orders of magnitude.

## Wrong turn 1: blaming `scale: 2`

302 calls had explicitly requested `scale: 2`. Double the linear size is 4x the pixels, so this
looked like the obvious waste. I wrote the rule "never use scale 2".

Then I measured bytes per call, split by scale:

| | Screenshots | Average |
|---|---|---|
| `scale: 1` | 103 | **201,503 B** |
| `scale: 2` | 63 | **35,081 B** |

The `scale: 2` shots were **cheaper**, by a lot. Because they were close-ups of small
components, while the `scale: 1` shots were whole 1512-wide artboards.

The rule was aimed at the wrong variable.

## What actually drives it: node size

| What was captured | Average |
|---|---|
| Full 1512-wide artboard | **400-614 KB** |
| A section inside it | ~80 KB |
| A single card or header | **35 KB** |

Cumulative cost per node in one session:

```
5.0 MB   15 captures   a detail page artboard
4.5 MB   12 captures   a home page artboard
1.6 MB    5 captures   a listing artboard
1.3 MB   15 captures   a hero section
```

**Three full artboards accounted for 11.1 MB of that session's 21.8 MB of screenshots.**

The cleanest evidence that node size dominates, not capture count: in another session, one node
shot **25 times** cost 1.5 MB, while a different node shot **19 times** cost 4.7 MB. Fewer
captures, three times the cost.

## Wrong turn 2: thinking it was about discipline

The second framing was "take fewer screenshots". Also not quite right. The measured waste was
more specific:

- **212 of 339 screenshots (62.5%)** fired immediately after a single edit
- **83** came immediately after another screenshot, with no work in between
- **195 (58%)** re-shot a node already seen — 144 distinct nodes, 339 calls
- **341 images** shared an exact byte length with an earlier one: ~40.9 MB of duplicate pixels

You can take plenty of screenshots cheaply if they are small. The rule that survives is about
*what* you capture, not *how often*.

## The compounding effect

Context grows and every call re-reads all of it:

| | Worst session |
|---|---|
| First call | 21,998 tokens |
| Median | 81,464 |
| p90 | **822,926** |
| Peak | **995,925** |

The last 10% of that session ran at roughly 40x the starting context. Three sessions of 800
calls cost dramatically less than one session of 2,534 calls doing identical work.

## What I changed

1. Capture the smallest node that answers the question. Full artboards only when judging whole
   composition, once, at the end.
2. Verify values by reading them: `get_computed_styles` (~900 B) instead of `get_screenshot`
   (~112 KB). 125x cheaper for confirming a hex or a spacing value.
3. Never re-shoot an unchanged node, never two in a row, never after a single edit.
4. Split sessions past ~300K context.

## Reproducing this

The transcripts are JSONL, one object per line, in
`~/.claude/projects/<project>/*.jsonl`. Some are over 100 MB — use `jq` on streams, never
`cat`.

Cost by session:

```bash
jq -s '
  map(select(.message.usage) | .message.usage) as $u
  | {calls: ($u|length),
     cache_read: ($u | map(.cache_read_input_tokens // 0) | add),
     output: ($u | map(.output_tokens // 0) | add)}
' session.jsonl
```

Bytes by tool:

```bash
jq -rn --slurpfile s session.jsonl '
  ($s | map(select(.type=="assistant") | .message.content[]? | select(.type=="tool_use"))
      | map({(.id): .name}) | add) as $names
  | $s | map(select(.type=="user") | .message.content[]? | select(.type=="tool_result")
      | {n: ($names[.tool_use_id] // "?"), b: (.content|tostring|length)})
  | group_by(.n) | map({tool: .[0].n, bytes: (map(.b)|add), calls: length})
  | sort_by(-.bytes) | .[:10][] | "\(.bytes)\t\(.calls)\t\(.tool)"'
```

Cost per captured node — the one that reveals whether you are shooting whole screens:

```bash
jq -rn --slurpfile s session.jsonl '
  ($s | map(select(.type=="assistant") | .message.content[]?
    | select(.type=="tool_use" and .name=="mcp__paper__get_screenshot")
    | {(.id): .input.nodeId}) | add) as $m
  | $s | map(select(.type=="user") | .message.content[]? | select(.type=="tool_result")
      | select($m[.tool_use_id] != null)
      | {node: $m[.tool_use_id], b: (.content|tostring|length)})
  | group_by(.node)
  | map({node: .[0].node, n: length,
         mb: ((map(.b)|add)/1048576*10|floor/10),
         avg_kb: ((map(.b)|add)/length/1024|floor)})
  | sort_by(-.mb) | .[:8][] | "\(.mb) MB\t\(.n) shots\tavg \(.avg_kb) KB\t\(.node)"'
```

If the average is above 300 KB, you are capturing artboards. If one node appears with more than
five shots, you are re-shooting something you have already seen.
