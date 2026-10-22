# How it works

## The roles in one picture

```mermaid
flowchart LR
    you((You))
    claude["Claude<br/>pa-claude"]
    mod["the mod<br/>runs the loop"]
    thinkers["thinkers"]
    expert["expert<br/>one per task"]
    coder["coder"]
    retrievers["retrievers"]
    ledger[("hooks and<br/>usage ledger")]

    you <--> claude
    claude --> thinkers
    claude --> retrievers
    mod --> expert
    expert --> coder
    expert --> retrievers
    coder --> retrievers
    ledger -. statusline .-> you
```

You talk with one agent, Claude. Claude drafts each plan and the mod shows it to you; after you approve it, the mod
runs one expert per task, each in a fresh context, while you keep talking with Claude. The expert briefs coders, who
edit, build, test and commit, and retrievers, who look things up and return only the answer. Every change an expert
wants to make to the plan goes to Claude, who settles what stays inside the milestone and asks you about the rest. A
task that needs your eyes pauses, and Claude turns its results into numbered decisions for you. Hooks record every
request in a local usage ledger, and the statusline shows it.

The mod is a Claude Code plugin the machine install registers in your user settings, so a bare `claude` loads it.
It is active only in a repository whose `.claude/pa.json` says `mod: on`, which the project install writes; anywhere
else it does nothing. Nothing starts on its own: at each session start the loop waits until you want the work to
go on and Claude lets it. Before that, PA3's session-start hook checks the mod and repairs a broken one, and installs
a new release under `upgrade: auto` ([Install](Install#when-something-breaks)). If the mod cannot load, the session is
plain Claude Code, which tells you what the hook found.

Claude always sees the card. Every fresh Claude starts with its slice of `HOW_WE_WORK.md`: the project, your
preferences in `## Developer`, the paths, the build and test commands, the conventions and the environment. Every
expert's brief carries the expert slice. When you state a preference, Claude writes it to the card first.

When a project that already had memories enters 3.2, its first session sorts them once. The mod asks you with your
first message; until the sort is done or you pause it, no plan is drafted or started. The memory curator then files
each memory by your policy, card first: preferences to `## Developer`, standing facts to the card's other sections,
norms to `rules/`, traps and techniques to the cookbook, and only what fits none of these stays a memory. Stale items
and items that contradict the way PA3 works are archived, nothing is deleted, and Claude tells you what went where.

File edits show on screen. When Claude, an expert or a coder edits or creates a file, you see the change the way
Claude Code shows its own: `Updated <path> (+N -M)` or `Created <path> (N lines)`, numbered lines, removed in red and
added in green, in a note marked with the agent's name and color, cut at about 30 lines. Commands, reads and
searches stay hidden. A coder's finish card lists the files its commit changed. On the phone (Remote Control) you
see the same diff.

## A phase, from plan to close

```mermaid
flowchart LR
    gen["generation plan<br/>phases and milestones"] --> plan["phase plan<br/>drafted by Claude"]
    plan -->|you approve| tasks["tasks<br/>one expert each"]
    tasks --> check{"milestone<br/>check"}
    check -->|green| close["PhaseEnd<br/>recap, decisions, audit"]
    check -->|red| tasks
    close --> plan
```

A phase has two gates: your approval of its plan, and a milestone check a machine can run. Between them nobody stops
to ask; a task that hits a wall comes back blocked with its evidence and a recommendation.

## One session that never fills up

You open one session and can keep it open for days or weeks. Nothing in it grows without bound:

- **The main session.** It is what you see, not a model's context: the mod answers every turn there itself, and no
  model ever reads it. Each of those answers tells Claude Code the main session holds no model context, so Claude
  Code's context meter stays at one token and never stops the session with "Context limit reached". Each time a task is
  marked done, and when you resume a session, the mod also trims the main session to the last finished task and
  everything after it, so it stays light on screen and on your phone. Nothing is lost: the transcript file keeps every
  row, the journal keeps the record, and each trim is one line in the journal. No model is involved in a trim.
- **Claude.** Your partner runs in its own context. While it waits, the mod keeps its cache warm for a time that
  shrinks as its context grows; after that, a fresh Claude seeded from the journal takes your next message
  ([Keeping caches warm](Warming)).
- **Experts and coders.** Each task starts a fresh expert, and each brief a fresh coder. One that nears 350k tokens of
  context hands off to a fresh one that picks up from its progress notes.

`/compact` does nothing in a PA3 project, and you never need `/clear` or a new session to keep going.

## The agents

| Role | Agent | Model, effort | What it does |
|---|---|---|---|
| Thinker | `pa-thinker` | Opus 5.5, max | Claude's second opinion on a hard question; it reads and thinks, and never edits. Asked for the deep-thinker by name, it runs on Fable 5.1 at max. |
| Expert | `pa-expert` | Opus 5.5, medium | Runs one task each in a fresh context: reads the plan, decides, briefs coders and retrievers, writes the task's log and summary. A task whose result rests on a judgment no test can settle runs it on Fable 5.1 at medium. |
| Coder | `pa-coder` | Opus 5.5, medium | The edit, build and test loop for one briefed change; commits when the tests pass. |
| Retrievers | `retriever-code`, `retriever-digest`, `retriever-web` | Haiku 5.5, medium | Answer one question about the code, a long document or the web, and return only the answer. |
| Auditor | `auditor` | Fable 5.1, medium | Reads a closed phase's audit of what agents carried in their context and proposes tools that would cut it. |
| Memory curator | `memory-curator` | Opus 5.5, medium | At the start of each generation, retires memories, techniques and rules that no longer apply; on a project's first run in 3.2, sorts its memories once. |

Claude itself (`pa-claude`) runs on the model and effort you pick with `/model` and `/effort`. The table shows Max 20x;
the expert, coder, thinker and auditor rows follow your plan's preset ([Install](Install#your-plan-picks-the-models)).
A task's coder can also be an [external coder](External-coders): the same `pa-coder` on DeepSeek or GLM through
OpenRouter, paid from your own key. It is kept to your project, PA3's judge decides the commands its rules don't
cover, and a model new to a project runs one coder at a time until a run comes back clean.

## What lives in your repository

- `phase-ends/`: the current phase's plan, task summaries and logs, and one PhaseEnd per closed phase.
- `GENERATION_PLAN.md`: the phases of the current generation with their milestones.
- `HOW_WE_WORK.md`: the card of standing facts each role reads a slice of.
- `rules/` and `cookbook/`: the rules the project keeps and the techniques it learned, one file each, with an index.
- `.claude/`: the agents, the skill, the commands and `pa.json`; `tools/`: the scripts the agents call.
