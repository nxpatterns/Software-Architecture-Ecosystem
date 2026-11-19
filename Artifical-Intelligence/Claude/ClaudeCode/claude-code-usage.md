# Where the Claude Code limit goes, and what to do about it

## Verdict

Your limit is mostly eaten by what Claude *reads*, re-sent with every request, not by what it writes.

**Three recommendations:** say "answer concisely", filter noisy command output, start a new session per task.

You do not need to install anything (e.g. Caveman) to get most of the benefit.

## Provenance

"Read today" means Claude fetched the page or file in this session. "Secondary" means Claude only saw third-party reports. "Unverified" means Claude could not check it and treat it as provisionally true, per my instruction.

## Fact Checks

| # | Claim in the video | Status | Basis |
|---|---|---|---|
| 2 | Caveman README: 6,983 tokens with no instruction, 4,334 with "Answer concisely.", 4,119 with /caveman | True | Read today in the repo README. It states caveman is "3% shorter" than "Answer concisely.", n=10 |
| 4 | Claude Code sends the whole conversation with every request, and again on every tool use | True | Read today, Anthropic "Manage costs effectively" |
| 5 | A one-line question in an all-day session draws usage for the whole conversation | True | Read today, same page, near verbatim |
| 6 | Caching makes the repeated part cheaper, not free | True | Read today, same page |
| 7 | Background subagent status updates now cost ~99% less | True but easy to misread | Secondary (ClaudeDevs, Nov 4). 99% is per status update. Anthropic's stated overall effect: about 5% less limit use in sessions with background subagents |
| 8 | A hook returning only error lines takes a log "from tens of thousands of tokens to hundreds" | True | Read today, same page |
| 9 | Anthropic's page has a hook "which keeps the last hundred lines of test output" | Wrong in detail | Read today. The hook greps FAIL/ERROR lines with 5 lines of context and caps at the *first* 100 lines of that. It does not tail the output |
| 12 | Code Mode shipped Nov 12, v2.1.323+, terminal only, env var `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` | True | Secondary, several consistent write-ups citing Anthropic's docs. I could not fetch the Anthropic page itself |
| 14 | PointFive: 38.4% less tool output, bill up 6.8%, ~3,000 runs | True | Read today (arXiv 2607.12161 abstract, PointFive page). 2,908 runs, 2,848 analysed |
| 15 | `/clear` costs nothing; `/compact` is itself a large request | True | Read today, Anthropic costs page |
| 16 | Anthropic does not publish how cached tokens count against Pro/Max limits | Consistent with what I read | The costs page says cached history "still draws usage" and gives no weighting for plan limits |
| 17 | Caveman CLI sends usage data by default; `caveman telemetry off` disables it | True | Read today in the repo README |

## What is most overstated or missing

**"It's not what Claude says" is too absolute.** Output includes thinking. Anthropic's page says thinking is billed as output and the default budget "can be tens of thousands of tokens per request". On the 5.5 models and Fable you cannot switch thinking off, only lower the effort. For a session at high effort this can be a first-order cost.

**Shrinking is a weaker lever.** The 6,200 to 293 figure is for one file. Caveman's own whole-session benchmark (read today) shows 33.2% fewer input tokens on six synthetic tasks built to favour it, 27.8% for test output, and 9.9% *worse* for HTML because it has no HTML compressor. What about HTML-heavy projects?

The PointFive study explains why. Cache traffic makes up most of the input-side cost, so the share that tool-output compression can touch is small. Their third arm, a proxy-style compressor, cost 48.4% more. The video cites this study fairly but still ends on "shrink".

**Session length is the lever the evidence supports.** That is the one cut that removes the cache traffic itself.

**Missing consumers, all documented by Anthropic:**

Agent teams: roughly 7x the tokens of a standard session when teammates run in plan mode.

Subagents: each sends its own requests against the same limit.

Cache expiry: the first message after a break longer than the cache lifetime reprocesses the full context at full rate. A long lunch in an open session is expensive.

CLAUDE.md: loaded every session. Anthropic recommends under 200 lines.

Scheduled tasks, `/loop`, goal check-ins: fire with full context while the session sits idle.

**The best diagnostic is undersold.** `/usage` on a paid plan shows attribution (skills, subagents, plugins, each MCP server) and concrete recommendations with a share of your recent usage. Press `d` or `w` for day or week, `f` to apply fixes (v2.1.305+). That replaces guessing.

## Applying it to the Newsletter Template Editor

### 1. Measure before changing anything

Run `/usage`, press `w`. Read the attribution and recommendation rows. Run `/context` in a session that feels expensive.

If one row says "long context" or "cache misses" at 40%, that is your answer and steps 2 and 3 are the fix. If subagents or teammates dominate, go to step 4.

### 2. One task, one session

Your repo already has the right structure for this: `docs/sessions/pdf-export/` with a locked contract. That is a handoff document. A new session reads Part III and starts clean, instead of dragging the whole negotiation behind every request.

Rule: when a task is done, `/rename` then `/clear`. Do not continue with the next block type or the next export path in the same chat.

Before a break longer than a few minutes in a big session, either finish or `/clear`. Coming back cold reprocesses everything.

Prefer `/clear` plus a short written handoff over `/compact`. Compact is a full read of the conversation.

### 3. Filter test and build output with a hook

Relevant if Claude runs your tests or builds repeatedly. Anthropic's example only matches `npm test`, `pytest`, `go test`. Below is an adaptation for an Angular repo.

Two changes versus Anthropic's version: it keeps the summary lines and the exit code, and it writes the full log to a file so Claude can read a slice instead of rerunning. That addresses the PointFive failure mode, where a cut removes something the agent needed and it goes looking again.

`~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "~/.claude/hooks/filter-test-output.sh" }
        ]
      }
    ]
  }
}
```

`~/.claude/hooks/filter-test-output.sh` (needs `jq`, then `chmod +x`):

```bash
#!/bin/bash
input=$(cat)
cmd=$(echo "$input" | jq -r '.tool_input.command')
log=/tmp/nte-test.log
pattern='^(npm test|npm run test|pnpm test|npx ng test|ng test)( [^;&|<>`$#\\[:cntrl:]]*)?$'
if [[ "$cmd" =~ $pattern ]]; then
  filtered_cmd="$cmd > $log 2>&1; rc=\$?; grep -n -A 8 -E '(FAIL|Error:|error TS|ERROR)' $log | head -120; tail -n 15 $log; echo \"exit=\$rc full log: $log\""
  echo "$input" | jq --arg filtered "$filtered_cmd" \
    '{hookSpecificOutput: {hookEventName: "PreToolUse", updatedInput: (.tool_input + {command: $filtered})}}'
else
  echo "{}"
fi
```

Test status: I ran the script standalone against a simulated run of 300 passing and 1 failing test. 303 lines became 19, failure and exit code intact, chained commands are not matched. I did not run it inside Claude Code or against your real runner.

Three things to adjust. The grep pattern must match your runner's actual failure format; check one real failing run. `ng test` must run with `--watch=false`, or it never exits. Verify with `/hooks` that it is registered.

Same idea applies to `ng build` and lint output if Claude runs them often. Extend the pattern only after `/context` shows they matter.

### 4. Check your own configuration

Agent teams cost nothing while unused, as far as I know (unverified). When you actually spawn teammates for this project, the 7x figure applies. For a frontend-only app with one release manager, a single session per task is likely cheaper. Your call.

Effort: if `/usage` recommends a lower `/effort`, try it for routine block and styling work and keep high effort for architecture decisions such as the print pipeline.

CLAUDE.md: keep it under 200 lines. Move workflow-specific material (release procedure, device-lab checklist, ListMonk template/body rules) into skills, which load only when invoked.

MCP: run `/mcp`, disable servers this project does not use. Prefer `gh` over a GitHub MCP server.

### 5. HTML is your project-specific risk

Generated newsletter HTML, inlined CSS and rendered templates are large and repetitive. If Claude reads full generated output to check a change, that lands in the context and stays there.

Ask for targeted checks instead: a grep for the changed block, a diff against a fixture, or a small script that asserts the property you care about and prints one line. No shrink tool helps here today; Caveman's own benchmark got worse on HTML.

Write specific prompts. "Fix the padding of the CTA block in `cta-block.component.scss`" reads two files. "Improve the newsletter styling" scans the repo.

### 6. Optional experiments, lowest priority

"Answer concisely." in CLAUDE.md: free, harmless, small effect. You already work this way.

Code Mode: experimental, terminal only, no published savings figure from Anthropic. Third-party write-ups say it works with agent teams only from v2.1.326. Try it on one mechanical multi-file change and compare the usage ring. Not a default.

Caveman: not needed for the above. If you want its `shrink` or `trial`, note the points in the next section first.

## Sources

- Anthropic, "Manage costs effectively": https://code.claude.com/docs/en/costs.md (read today)
- Caveman repository, README and LICENSING.md: https://github.com/JuliusBrussee/caveman (cloned and read today)
- Weinberger, Hozez, "Token Reduction Is Not Cost Reduction", arXiv 2607.12161: https://arxiv.org/abs/2607.12161 (abstract read today)
- PointFive summary table: https://www.pointfive.co/AI-Research/
- Code Mode write-up (third party): https://flaviocopes.com/claude-code-code-mode/ (read today)
- Reset announcement coverage: https://www.indiehackers.com/post/tech/anthropic-gave-claude-subscribers-a-free-reset-after-issues-ate-into-their-limits-SEySXdRlLVK6y9tdIJHt
- Subagent status change coverage: https://www.techcityauthority.com/2026/11/claude-code-subagent-status-cost-cut.html
- Video: https://www.tiktok.com/@thehypekevin/video/7709014272319294728
