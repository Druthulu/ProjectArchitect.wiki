![Project Architect 3.0](https://raw.githubusercontent.com/Druthulu/ProjectArchitect/main/project-architect-3.0/docs/images/banner.svg)

Project Architect turns a Claude Code session into a small team that works from a plan. You open a bare `claude`
and talk with one partner, Claude. Claude drafts each phase with you; once you approve it, the mod (a plugin the
installer sets up) runs every task in the same session with a fresh expert, the expert briefs coders and
retrievers, Claude settles every change to the plan or asks you, and the phase closes only when its milestone check
passes. What the work produces (plans, task summaries, decisions, rules,
techniques) lives in files in your repository, so every later session starts cold from them instead of replaying a
transcript.

Version 3 is a rebuild for token economy: each role runs in its own small context, and a local usage ledger prices
every request and shows on the statusline what the structure saved. This wiki describes version 3.36.10, PA 3.3.

![A new project from claude to the phase close](https://raw.githubusercontent.com/Druthulu/ProjectArchitect/main/project-architect-3.0/docs/images/pa3-new-project-run-demo.gif)

*A new project from `claude` to the phase close, sped up. Recorded on an earlier version, which ran a separate
router session and planner agents; in PA 3.2 Claude and the mod do that work in one session, and you approve
plans in the plan-mode view. The experts briefing a retriever and coders, and the close, work the same way.*

## Start here

- [What PA3 is and does](What-PA3-does): generations, phases, memory across sessions and what a project learns, in
  plain words.
- [Install](Install): the three steps, how your plan picks the models, updating and removing.
- [Set up a repository](Set-up-a-repository): the step for each repository, with a recording.
- [How it works](How-it-works): the roles in one picture and what each agent does.
- [A day in the life](A-day-in-the-life): what a working day with PA3 looks like.
- [How PA3 knows a project's past](Project-past): what a fresh Claude starts with, and how it finds the rest.
- [The statusline and the savings](Statusline-and-savings): every line of the statusline, and what the savings
  figures mean.
- [When PA3 needs you](Notifications): the moments it stops for you, its Windows toasts, and pushes to your phone.

## Benched, tested, signed

- [The bench](Bench): a blind benchmark harness for the agents' prompts. Each agent runs fixed tasks in scratch
  clones and is graded by hidden tests, not by a model. GitHub Actions runs it every week and publishes the results,
  and it decides which model each role runs on (Opus 5.5, Sonnet 5.5 and Haiku 5.5, with the numbers).
- [Tests](Tests): about 3,250 tests on Linux, Windows and macOS for every release, with the Allure and coverage
  reports.
- [Security](Security): every release signed and scanned on VirusTotal, and how to check one yourself.

## More

- [External coders](External-coders): a task's coding on DeepSeek or GLM through OpenRouter, on your own key, with
  the bench numbers, the costs, the setup, and how PA3 keeps them safe and learns from each run.
- [Savings the ledger can't see](Uncounted-savings): the Task tools and recaps PA3 turns off, and why no figure
  counts what that saves.
- [Keeping caches warm](Warming): how long each kind of agent is kept warm while it waits, and the history behind
  the numbers.
- [Why PA3 stays serial](Speedups): the parallel speedups that were studied and not taken.
- [FAQ](FAQ): settings, commits, privacy, big projects, costs, models, and more.
- [History](History): what 2.0 cost and why 3.0 exists.

The repository: [README](https://github.com/Druthulu/ProjectArchitect) ·
[INSTALL.md](https://github.com/Druthulu/ProjectArchitect/blob/main/project-architect-3.0/INSTALL.md) (every
switch) · [CHANGES.md](https://github.com/Druthulu/ProjectArchitect/blob/main/project-architect-3.0/CHANGES.md).
