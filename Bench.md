# The bench

`/bench` measures the agents themselves. It runs fixed fixture tasks through each agent headlessly and grades them
without a model in the loop: hidden tests decide the coder tasks, including a bug-hunt tier on a 2,000-line fixture
repository; a pinned fixture coder carries out an expert's brief and the hidden tests decide whether the brief was
right; planners, the critic, review and the router are checked against their contracts, and the planners, the
critic and review also get a blind rubric score from a pinned grader. Suites: `light` (the default), `full`,
`canary`, or one agent. Every result records the agent's model, effort and body hash, the fixture hash, the harness
version and your plan's preset.

## The public series

The public series is in the repository's
[`bench/results/`](https://github.com/Druthulu/ProjectArchitect/tree/main/bench/results). The project's own Action
runs the light suite every week and the full suite every fourth week, and publishes each result there.

## Running it yourself

`/bench` reads that series first and compares each installed agent with it: `match`, `update`, `run-offered`,
`lightly-altered` or `no-series`. It suggests a run only for an agent the series cannot speak for, one you edited or
wrote yourself, and runs only when you say so, within a budget of your five-hour window: the light suite stays under
4 % of it and the full suite under 10 %. Your own runs stay on your machine.
