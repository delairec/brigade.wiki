What each word of brigade means, in one line, and which page holds the whole of it: read this page first when a word
of another page is unknown.

| Word | What it is | Page |
|---|---|---|
| operational corpus | the git repository `brigade init` creates in `$XDG_CONFIG_HOME/brigade/`, holding `_schema.awawa` and the entities brigade records: projects, requests, studies | [Install](Install) |
| `config.toml` | the machine configuration, beside the operational corpus and never committed | [Install](Install) |
| project | a git repository brigade works on, a `PROJECT` entity of `projects.awawa` in the operational corpus, the registry; its `SLOTS` bounds its live build runs | [Projects](Projects) |
| forge | where a project's pull requests live: `github` for a remote on github.com, or `none` | [Projects](Projects) |
| `POLICY` | the entity that sets, per project, how brigade acts on it: `PLAN_REVIEW`, `WAVE_START`, `REVIEW`, `VERIFY_ROUNDS`, `HANDOVERS`, `AUTO_MERGE`, `AUTO_RATIFY`, `SAMPLING` | [Tick and scheduler](Tick-and-scheduler) |
| `[forge_accounts]` | the table of `config.toml` that binds a forge login to each slot, `plan`, `build`, `review`, `remediate`, `rebase`, `report`, `triage`, `rules` and `explore`, and to the key `cli` for the gh calls brigade makes itself | [Waves](Waves) |
| request | what the user wants for one project, in their words, and the plan it receives, a `REQUEST` entity | [Waves](Waves) |
| plan | one `MILESTONE` and its tasks, recorded for a request on the branch `plan/<request>` | [Waves](Waves) |
| milestone | a `MILESTONE` entity of the project corpus whose tasks merge into the branch `integration/<slug>`; reached when the user merges its pull request into the main branch, the tick committing `STATUS reached` on its branch before opening it, held while one of its tasks is `draft` or `todo`, and taking no task once reached | [Tick and scheduler](Tick-and-scheduler) |
| wave | a batch of ratified tasks started together, recorded in the ledger alone, with no branch and no pull request of its own | [Waves](Waves) |
| task | a `TASK` entity of the project corpus, delivered by a build run on the branch `<prefix>/<id>-<slug>` | [Tasks](Tasks) |
| preflight | the deterministic checks of the pull request of a task, before any judgment | [Preflight](Preflight) |
| verdict | `pass` or `changes`, the judgment of a review run on the pull request of a task, recorded as `task.verdict` | [Verification](Verification) |
| finding | one defect a verdict names, graded `critical`, `high`, `medium` or `low`, which a remediation run answers | [Review answers](Review-answers) |
| procedure | a Markdown file whose front matter declares `capabilities`: what the agent is asked to do | [Runs](Runs) |
| slot | what a procedure calls, never a role: `plan`, `build`, `review`, `remediate`, `rebase`, `report`, `triage`, `rules`, `explore` | [Roles](Roles) |
| role | a Markdown file, a front matter then the system prompt, that a slot resolves to | [Roles](Roles) |
| client adapter | what runs the agents: `claude-code`, `fake`, or an executable `brigade-client-<name>` | [Client adapters](Client-adapters) |
| probe | the operation by which an adapter declares its operations, its features and the model of each reasoning level | [Client adapters](Client-adapters) |
| run | a procedure run as a slot through the client adapter, kept in `$XDG_STATE_HOME/brigade/runs/<run id>/` | [Runs](Runs) |
| segment | one launch of the client within a run; a run cut and resumed is one run of several segments | [Runs](Runs) |
| progress file | `progress.awawa` or `progress.md`, what a run hands from one segment to the next | [Runs](Runs) |
| tick | one pass that builds a snapshot of the facts, plans the actions they call for and applies them | [Tick and scheduler](Tick-and-scheduler) |
| scheduler | what fires `brigade tick --once` every five minutes: `systemd`, `cron` or `loop` | [Tick and scheduler](Tick-and-scheduler) |
| ledger | every event brigade records, one JSON line in `$XDG_STATE_HOME/brigade/ledger/<YYYY-MM>.jsonl` | [Ledger](Ledger) |
| trail | the JSON lines of the subprocesses one invocation started | [Trails](Trails) |
| inbox, signal | the signals brigade records: facts seen by a connector, a note, the answer of a study | [Inbox](Inbox) |
| study | deterministic collectors, then at most one judging run, then an output, a `STUDY` entity | [Studies](Studies) |
| collector | a step of a study that gathers items without a model: a collector name and its parameters, or `shell: <command line>` | [Studies](Studies) |
| dashboard | the local page `brigade serve` serves on `127.0.0.1` | [Dashboard](Dashboard) |
