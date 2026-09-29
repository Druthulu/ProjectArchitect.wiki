# A day in the life

You open `claude` in the repository. The router reads a small generated seed: where the plan stands, what you left
in the inbox, which deferred items belong to the phase ahead. If a new release is out, it applies it first and
tells you what changed.

If no phase is open, the planner drafts the next one from the generation plan: a milestone the closing check will
verify, and tasks that each name their files, what done means, the command that proves it, and the earlier task
summaries the expert must read. Every deferred idea gets a line: done in this phase, postponed to a named one, or
dropped. The router shows you a summary and asks for approval. This is the first of the two gates a phase has.

After approval it runs. The router spawns one expert per task. The expert reads only the plan's context, its own
task and the summaries it was pointed to, decides how to do the task, and briefs a coder for each change and
retrievers for each lookup. Coders commit when their tests pass; the expert writes a full log and a short summary
that the next task will read. If an expert wants to change the plan, the critic decides; if a task hits a wall, it
comes back blocked with its evidence and a recommendation. Nobody stops to ask between the gates.

You watch the [statusline](Statusline-and-savings): the running task and the phase's progress, your 5-hour and
7-day usage, your pace through the week, and what the helpers saved for this session, this project and your
account. You can talk to the work at any time: `/discuss` to think something through, `NOTE:` for the running task,
or a line in the inbox for later. A [notification](Notifications) fires only when something waits on you: a question,
a review, a plan to approve, a close to confirm.

A task marked for review pauses. The review agent reads its results and brings you numbered decisions, each with a
recommended answer, and the task closes on your word. If the five-hour window passes 90 %, the router finishes the
running task, pauses, and schedules its own resume just after the window resets.

When the last task is done, the router asks whether there is anything else before it closes. Then a closing expert
runs the milestone check. A green check assembles the phase's PhaseEnd: a plain-English recap, the decisions that
still bind, what was deferred, every agent run with what it saved, and an audit of what the agents carried in their
context. Techniques the phase learned go to the cookbook, candidate rules wait for your ratification at the next
plan, and the phase is archived. You push when you like; PA3 never does.

The next session starts cold from those files. Nothing depends on a transcript surviving.
