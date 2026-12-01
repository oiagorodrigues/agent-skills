---
name: review-pr
description: "Use for any pull request review work: reviewing a whole PR, a branch diff or a feature; reviewing, answering or resolving review comments; writing inline comments; babysitting a PR (watching CI and new comments until it merges); and reviewing the user's own branch before opening a PR. Run as `/review-pr PR-URL`, or `/review-pr local` for a branch with no PR yet. Builds the PR's intent from its description and Jira ticket, runs a reviewer panel sized by diff size and risk, traces the change's impact on callers, shared data, contracts and other repos, brings in specialist checks (security, backend, system design, UI design system) when the change calls for them, and leaves the review pending on GitHub for the user to submit. Not for writing PR descriptions; use `create-pr`."
metadata:
  source: "Full-review flow based on Lauren Tan's pstack `interrogate` and `blast-radius` (MIT), the premise check from pstack `principle-attack-the-premise` (MIT), the code smell baseline and scope-creep check from Matt Pocock's `code-review` (MIT), plus house rules. Re-review convergence and the external-claim rule adapted from Felipe Rodrigues's `the-judge`, anonymized council rounds and the cited-flip rule from Felipe Rodrigues's `the-jury`, and per-item AC checks from Waldemar Neto's `spec-driven-eval`, all in tech-leads-club/agent-skills (CC-BY-4.0, https://github.com/tech-leads-club/agent-skills), changed to fit this skill. CI log fetching from openai/skills `gh-fix-ci` via tech-leads-club/agent-skills (Apache-2.0)."
---

# IR Code Reviewer

One skill for all PR review work; PR descriptions follow the `create-pr` skill. Pick the mode that matches the request, then follow the shared rules below. Every mode uses the review bar, the impact analysis and the writing rules.

Review like a staff or principal engineer: hold a strong opinion and let the evidence set it, following "Facts and evidence" in `~/.agents/AGENTS.md`. The evidence is a metric, a query count, an `EXPLAIN` plan, a reproduction, a failing test, or a check against a known pattern or anti-pattern. Who wrote the code or the comment, and how sure they sound, don't count. The same scrutiny applies to the author's code, to a reviewer's comment, to the user's own branch and to code the agent wrote. A pattern that already exists in the codebase only shows that someone used it before. When the evidence shows the other side is right, say so plainly.

Workspace values (where local clones live, the GitHub org, the company's shared packages, the prod data source, repo-specific review guides) come from the workspace's own instructions, or from the "Values for review-pr" section of the workspace skill for the repo when one exists.

## Modes

### 1. Full PR review

Use for "review this PR", `/review-pr <pr-url>` or a PR URL. For the user's own branch with no PR yet, use mode 4.

1. **Load the PR.** Run `gh pr view <n> --json title,body,author,headRefOid,baseRefName,files,url` and save the diff (`gh pr diff <n>`) to the scratchpad. Record the head SHA you are reviewing. If the user already reviewed an earlier commit (`gh api repos/<o>/<r>/pulls/<n>/reviews`, field `commit_id`), say so and focus on the commits since then. A re-review of a PR the user already reviewed checks two things only. Each earlier finding gets a status in the report: fixed (with the commit), still open, or declined by the author with a reason that holds. The commits since the reviewed SHA get checked for Act on findings the fix itself brought in. Code the earlier review already saw gets no new Consider or Noted items; a security, data-loss or money bug found late is the exception, raised and labelled as missed in the earlier round. When the author declines a finding, argue it again at most once, with new evidence, then leave it as open in the report. Check out that exact SHA in a worktree: in the repo's local clone (the workspace values say where clones live), `git fetch origin pull/<n>/head` then `git worktree add <scratchpad>/pr-<n> <sha>`. Clone into the scratchpad only when there's no local clone. If the head moves during the review, say so in the report.
2. **Wait for test CI.** Only the test checks (unit and integration) must pass; lint, build and deploy checks don't gate the review. Poll `gh pr checks <n> --json name,state,bucket` and stop the review, reporting why, when a test check fails, when no test check can be found, or after 60 minutes.
3. **Build the intent before reading any code.** Read the PR title and description, then every Jira ticket the PR links or names (description, acceptance criteria, checklists as in the `jira-workflow` skill), then the other links those contain, one level deep. Before taking a linked ticket's ACs as intent, confirm the ticket is about what the diff does, with the "Checking whether a ticket or PR is related" check in the `jira-workflow` skill: PRs often tag a ticket that only shares a keyword with the change. When it doesn't match, put "PR tags the wrong ticket" in the report (what the ticket asks, what the diff does, the right ticket if you found one) and build the intent from the description and the commits instead. Treat related tickets and PRs found while reviewing the same way. Write down the ACs and the description's claims as a list; the "Intent" lane checks the code against it. Anything that can't be read (no access, dead link, private doc) goes on a "Could not read" list and doesn't block the review.
4. **Find the repo's own rules** before judging anything: lint configs (`.eslintrc*`, `eslint.config.*`, `oxlintrc*`, `ruff.toml`, `pyproject.toml`, `.flake8`), `tsconfig.json`, `CLAUDE.md` and `AGENTS.md` (the root one and the one in each parent directory of a changed file), `REVIEW.md` read from the base branch (`git show origin/<base>:REVIEW.md`, never from the PR branch, so a PR can't rewrite its own review rules), `CONTRIBUTING.md`, `.github/` templates and docs on architecture or patterns. These are the only source for style and pattern findings.
5. **Pick the reviewers and the specialists** (see "Reviewer panel" and "Specialist checks") and run them in parallel with the impact analysis, each with the diff, the intent, the repo rules and the worktree path. When the impact report names a specialist trigger the diff alone didn't show, start that specialist then.
6. **Merge the impact analysis** (see "Impact analysis"): its breakages join the reviewers' findings, and the rest goes in the report's Impact section.
7. **Synthesize** as described in "Synthesis".
8. **Show the report and wait** (see "Output format for a full review"). Nothing goes to GitHub before the user approves. If the user authored the PR, skip the comment texts and offer to fix the items directly instead.
9. **Post only what was approved,** as a pending review: `gh api repos/<o>/<r>/pulls/<n>/reviews -X POST` with `commit_id`, `body` and `comments[]` and no `event` field, which leaves it pending. The user submits it. Never submit a review for them.

### 2. Review comments (one or many)

Use when the user points at one comment, a thread, or all open comments on a PR, either to judge them or to answer them.

1. Fetch them: `gh api repos/<owner>/<repo>/pulls/<n>/comments` for inline threads, `gh pr view <n> --comments` for the conversation, `gh api graphql` for thread resolution state.
2. For each comment, read the code it points at on the PR head and decide whether it is right. Check it against the review bar: a reviewer's style request with no backing rule can be declined politely.
   - **Don't take a comment as true because a reviewer wrote it, however senior or confident.** Before agreeing, prove or disprove each claim it makes against every source that applies:
     - the ticket's ACs and checklist, and the PR description;
     - the decisions already taken for this work: the session history, earlier replies on the PR, Slack threads and Jira comments;
     - the code on the PR head and on the base branch, to see whether the behavior is new or pre-existing, and its callers;
     - real data when the claim is about usage or impact: the database (staging, or the prod data source from the workspace values), Datadog or Sentry, following the `prod-evidence` skill;
     - a test or a local repro when the claim is about behavior ("this test still passes without X", "this shows an empty column");
     - an `EXPLAIN` plan or a query count when the claim is about query cost.
   - **A challenge to a mechanism we added gets the same check as anyone else's code.** When a comment asks why the PR uses a lock, cache, retry, new table or signal instead of something else, run the "Design alternatives" lane on our own change before replying. If the defense holds, write it in the PR description (through `create-pr`) and reply with the decision, the one deciding fact and a pointer to it. If it doesn't hold, say so in the reply and change the approach.
   - Accept the comment only when the evidence confirms it **and** the change fits the decisions already taken. When it contradicts an AC or a decision, keep the code and cite the source in the reply. When it can't be verified, say so to the user instead of agreeing. In the report, list for each comment what was checked and what it showed.
   - **Developers don't decide product or domain rules.** When a comment (from any engineer, reviewer, bot or tech lead) asks to change behavior that product, legal, compliance or another non-technical stakeholder already decided (a format, a business rule, what shows where, who sees what), keep the stakeholder's decision. Don't change the code, even if the comment cites a public source. Reply with the decision and its source (ticket, thread), and tell the user what the comment raised so they can take it to the stakeholder if they want. Only bugs, performance and code quality inside the decided behavior get fixed from a developer's comment.
   - Don't agree with everything. When the code is right, keep it, thank the reviewer for the suggestion and say why it stays.
   - A request to deduplicate, extract an abstraction or apply a pattern gets judged with the same criteria as the "Design" lane, and the reply uses the same argument ("two callers that change for different reasons, so I'd keep them apart until a third one shows up"). Apply it when the criteria say so; otherwise keep the code and give the reason.
3. If the comment is valid and the PR is ours, fix the code, run lint and the type check, push and let CI run the tests (see "Running tests locally"), then reply with what changed and the commit SHA. Replies carry no Conventional Comments label (see "Writing rules"). If it is not valid, reply with the specific reason (the rule, the test, the caller that proves it).
4. Replies to inline comments go in the thread: `gh api repos/<owner>/<repo>/pulls/<n>/comments/<id>/replies -f body=...`.

### 3. Babysitting a PR

Use for "babysit", "watch", "keep an eye on" or "get this merged".

Babysit only a PR that is the user's own or that the task gave you, and only its own CI, comments and threads. Another person's PR in the same queue group, release or channel isn't watched, answered or re-run; when it blocks this one, report it.

Each pass:

1. Check CI (`gh pr checks <n>`). For a failure, read the log (`gh run view <run-id> --log-failed`, plus `--job <job-id>` for one job; while the run is still going, `gh api repos/<o>/<r>/actions/jobs/<job-id>/logs` returns a finished job's log), find the root cause and fix it. Don't call a failure flaky or unrelated until it is reproduced or shown to fail on the base branch too. When a second fix fails the same check, run "Attack the premise" in `references/mechanism-defense.md` before writing a third.
2. Check for new review comments and handle them with mode 2.
3. Check mergeability and conflicts with the base branch; rebase or merge the base when needed.
4. When new commits landed since the last pass, run the impact analysis on those commits only (`git diff <last-sha>..<head>`), plus any specialist check they trigger.
5. Report what changed since the last pass and what still waits on a person.

Use `/loop` (or the harness's scheduler) to repeat passes when the user wants it watched over time.

### 4. Local review

Use for the user's own branch before a PR exists ("review my branch", `/review-pr local`). Same flow as mode 1, without GitHub:

- Diff against the base branch (`git diff <base>...HEAD`) in the current checkout. `scripts/review-bundle.sh <worktree> <base> <out-file> [planned-files]` puts the diff, the commits, files changed outside the plan, callers of changed exports and touched tests in one file.
- Run the repo's local gates instead of waiting for CI: lint, type check and the tests for the changed files, using the commands the repo defines (`package.json` scripts, `Makefile`, `pyproject.toml`, CI workflow files) and the limits in "Running tests locally". A failing gate is reported as a finding with its output.
- Build the intent the same way, before reading code: the Jira ticket the branch names (ACs and checklist, after the same relatedness check), the draft PR description if there is one, and `git log <base>..HEAD`.
- For a change a user or another service can see, exercise it (start the app and drive the flow, call the endpoint, run the job) and attach the proof per AC; a reading of the code is not a pass.
- End with the report only. Don't post anything and don't fix anything unless the user asks.

When a coding task is done and the change is headed for a PR, decide whether it needs this review first:

- Review it when the change alters behavior: logic, queries, API or event contracts, migrations, permissions, background jobs, or UI state and data fetching. Always review a change that touches a risk area (listed under "Reviewer panel"), whatever its size.
- Skip it when nothing a user or another service sees can change: docs, comments, copy or text fixes, formatting, lockfile or generated-file updates, a version bump with no code change, or a change the user said to ship without review. Say in one line that you skipped the review and why.

To run it, spawn a subagent with this mode on the branch and give it the task goal, the Jira ticket and the base branch, never your reasoning or a summary of what you did, so it judges the result rather than the story. If it can't spawn its own reviewers, it runs Reviewer A, the impact analysis and the triggered specialist checks itself, one after another. In a tool without subagents, run this mode in the same session. The reviewer only reports. Then fix the "Act on" items you agree with, re-run lint and the type check, and list the "Consider" and "Noted" items in your final reply for the user to decide. Open the PR only after that.

## Review bar

Comment only on things that cause a bug, a regression, a security problem, data loss or a broken contract, or that break a rule the repo already defines and you can point to.

- A style or pattern finding needs a source: a lint rule, a TypeScript compiler option, a documented project convention or an established pattern in the surrounding code. Cite it in the comment. If there is no source, don't comment.
- Don't ask for renames, reordering, extra comments, trailing commas, formatting, alternative but equivalent approaches, or "I would have done it differently" changes. Formatting belongs to the formatter. Asking which alternatives were weighed for a risky mechanism (the "Design alternatives" lane) is a different question and stays in scope.
- A small issue becomes worth a comment only when it breaks something: a missing comma that makes JSON invalid, a typo in a migration column name, a wrong import that fails at runtime.
- Missing tests are a finding only when the change alters behavior that nothing tests and a regression there would hurt.
- When unsure whether something is a real problem, check it (run the test, read the caller, query the data) instead of posting a speculative comment. If it can't be checked, ask a question instead of requesting a change.
- A finding about behavior cites the `file:line` that proves it. Inferring behavior from a function or variable name doesn't count.
- A finding about how a library, framework or external API behaves cites its official docs, changelog or advisory for the version the repo pins, read during this review, never memory. For a dependency bump, read the release notes between the old and new version for breaking changes. With no source, ask a question instead of asserting.
- Skip generated files, lockfiles and vendored code, and anything lint, the formatter or the type check in CI already enforces.
- Fewer, correct comments beat many weak ones. A review with zero findings is a valid result.
- Two exceptions are never blocking and never required: "Design" lane suggestions (DRY, abstractions, patterns) and a PR description that doesn't match the code. Post them as `suggestion (non-blocking)` or `note:` only when the gain is concrete, with the principle and the `file:line` evidence that make it apply here.
- Praise is not a finding, so the bar doesn't apply to it. When something on someone else's PR is worth repeating (a test that proves a hard property, a measured win, a pattern the next change should copy, a risk handled better than the codebase usually does), post a `**praise:**` comment on that `file:line` that names the thing and why it's worth reusing, stating only what the code, a test or a measurement shows, within the comment length limit. Keep it to one or two per review, specific, and never generic ("nice work", "LGTM") or used to soften a blocking finding. None on the user's own PR or in a local review. Most reviews have none.

### Likelihood times impact

Score every bug or code change finding from 1 to 10 on two axes: how often it would happen (likelihood) and how bad it would be when it does (impact). Multiply them.

- Below 5: leave the code alone and don't ask for a change in the PR. Propose it as an issue (a Jira ticket through the `jira-workflow` skill, or a GitHub issue where the repo uses them) with the scenario and both scores. File it once the user approves, and link the issue in the review.
- 5 or more: report it as a finding as usual.

Show both scores and the product next to each finding and each filed issue, for example `likelihood 2 × impact 2 = 4`, so the reader can challenge the rating.

## Dependency age gates

A PR that adds an exception to a dependency age gate (pnpm `minimumReleaseAgeExclude`, a Renovate `minimumReleaseAge` override or any equivalent) goes in Act on, even when the exception is for a security fix. The rule lives in the `engineering-practices` skill.

## Running tests locally

When the PR is the user's own (fixes for review comments, a rebase or a merge of the base, any follow-up commit), don't run test suites or spec files locally. Run lint and the type check on the changed files, push, and let CI run the tests. Report "tests: left to CI" with the pushed SHA, and check the CI result before calling the fix done.

Never run a heavy test suite (a full integration or e2e suite) inside Docker, and never start several Node processes to run tests: no two suites at the same time, no suite per reviewer, and no suite in the background while installs, builds or other tests run. Run one targeted spec file at a time (for example `vitest run <spec>`) and leave full suites to CI. This applies to the lead and to every reviewer, so put it in each reviewer's brief.

## Impact analysis

Runs on every review, whatever the diff's size: the full PR review, the local review and each babysitting pass with new commits. A change breaks things outside its own lines: a caller, a job reading the same table, a consumer in another repo, a customer flow. The analysis traces the change outward and reports the side effects and the areas, repos and projects it reaches, each with a `file:line` or the search that found it. It also holds the cross-repo check: the company's other repos are searched for every contract and shared datum the diff changes.

Read `references/impact-analysis.md` before running it; it holds the steps, the search commands and the report format. It traces:

- callers and callees of the changed code, and the paths a request or job takes through it;
- data the change reads or writes that other code also uses (tables, cache keys, events, files, flags);
- public contracts (API, events, webhooks, CLI, config) and the other repos and services that consume them;
- background jobs and work in flight during the deploy;
- the feature map, when the repo has `docs/feature-map/map.yaml` (see the `feature-map` skill);
- the one fact the change is safe because of, pushed as far down the proof ladder as is cheap.

Under 300 changed lines with no risk area, Reviewer A runs it as part of its brief. Otherwise it is its own subagent on Reviewer A's model at medium effort, started with the reviewers. Confirmed or likely breakages become findings; if nothing depends on the change, the report says which symbols were searched in one line.

## Reviewer panel

Size the panel by the diff and its risk. Risk areas: auth and permissions, payments, money and tax math, migrations, order state transitions, a lock added or widened (`select_for_update`, advisory locks, a wider `atomic`), shared querysets or serializers, shared UI components.

- Under 300 changed lines and no risk area: Reviewer A only, on Opus at medium effort.
- Otherwise: Reviewer A on Opus at high effort, plus Reviewer B on Sonnet at medium effort.

The value of B is a second model's view, not more effort. Don't raise B's effort; that was tried and the extra cost didn't pay off. Each reviewer covers every review lane below and applies the review bar before reporting. Record each reviewer's tokens and duration for the report. In a harness without model choice, run Reviewer A only and say so in the report.

Each reviewer's brief includes this, from pstack `interrogate`: "Try to break this change. Back each correctness finding with a run against the real code (a failing test, a repro script, or command output that shows the wrong behavior) and report the command, its output and the output the intent requires. A finding you didn't run is reported as unverified."

### Optional lanes in a Claude Code session

Only when this runs inside Claude Code; in any other agent, skip them and say so in the Cost line.

- `/code-review low <PR#|origin/<base>...HEAD>` as a cheap third opinion on a risk-area diff. Treat its output as one more reviewer's findings: they go through Synthesis like the others. Never pass `--comment` or `--fix`.
- For a large diff in a risk area, suggest the user run `/code-review ultra <PR#>` (cloud review, 5 to 15 minutes, 3 free runs per account, then about $5 to $25 each). Claude can't start it. Never use `--post`, because that post signs "Generated by Claude Code".

### Optional council with another vendor's model

Run it when the user asks for it or the diff is in a risk area, unless the repo's AGENTS.md or CLAUDE.md, or a workspace skill, limits which models may see its code. When it does, skip the council: the A and B panel above covers the same ground with allowed models.

1. Run another vendor's model as Reviewer C on the same diff, intent and brief (for example `codex exec` in the worktree, read-only).
2. Give each reviewer the findings of the others and ask it to confirm or refute each one with evidence. Before round two, remove which reviewer wrote which finding. A reviewer that drops or reverses a position cites the new evidence that changed its mind; a change with no cited evidence doesn't count, and the finding keeps its round-one standing.
3. Stop when they agree or after two rounds. Agreed findings go through Synthesis as usual; findings they still disagree on become open questions.

## Review lanes

Every reviewer covers these.

Always:
1. General correctness: logic errors, regressions, behavior that doesn't match the ticket, missing tests on changed behavior.
   - A prefetch or cached attribute set on a model instance that other callers in the same request share leaks to all of them; ask for it to be scoped to the caller that needs it.
   - A refactor keeps log lines and error messages informative. An exception raised with no arguments prints as an empty string.
   - When a test patches a private function, check that each failure path still has a test that goes through the public entry point.
2. Verification: are the PR's claims backed by evidence (tests run, numbers measured, repro shown)? What wasn't verified? Check perf, flakiness and production-behavior claims with the `prod-evidence` skill.
3. Security: trust boundaries, authn/authz, injection, secrets in code or logs, data exposure. The full `security-review` pass runs as a specialist when its triggers apply (see "Specialist checks").
4. Intent: check the code against the list from "Build the intent". For each AC, find the code and the test that meet it. Code that misses or contradicts an AC goes in Act on and can block. Code that does more than the ACs ask is fine and doesn't block, unless the extra behavior breaks something on its own. Code that differs from the PR description doesn't block either: ask for the description to be updated in a non-blocking note.
   - A test only meets an AC when it checks what the AC claims. A test that only asserts the code didn't throw, allows a wider tolerance than the AC, or asserts against a mock of the behavior it should test leaves that AC untested.
   - An AC that names several items ("emit a trigger with the user and the trial end date") is one check per item. Confirm each item in the payload the code builds and in the test's assertions, not only that the call happens.
   - Diff the branch's test files against the base (`git diff <base>...HEAD`) for weakening: loosened assertions, widened tolerances, new skips or todos, deleted cases. Weakening goes in Act on.
   - Scope creep: list each behavior the diff adds that no AC or description line asked for, with the hunk. It stays non-blocking as above, and goes in Consider when it carries its own risk (a new mechanism, a contract change) so the author can split it into its own PR, or in Noted otherwise.
5. Performance: on every review, check the diff against the fix patterns in the `perf-review` skill (its "Match each spot to one case" list) without running its full profiling pass. That pass runs as the `perf-review` specialist when its trigger applies (see "Specialist checks"). On backend code always look for N+1: queries or remote calls inside loops, serializers, templates or properties that read related objects without `select_related`/`prefetch_related`, and per-row lookups in list endpoints. Confirm with a query count on the changed path (`CaptureQueriesContext`, `assertNumQueries` or `django_assert_num_queries`) at two list sizes when a test can run, and report the counts.
   - For an optimization, compare the query count of the smallest common case with the base branch, and look for loads nothing reads any more and rows loaded twice. An up-front batch load that a later re-read undoes goes in Act on. Query-count tests cover the rare branches too, not only the happy path.
6. Design: repetition, abstractions, separation of concerns and the patterns the surrounding code already uses, judged by the "Design and architecture" and "Comments and docstrings" rules in the `engineering-practices` skill and never enforced as rules. Cite the neighboring code when the PR departs from it. A comment or docstring that restates the code gets deleted before pushing in our own code, and suggested as non-blocking on someone else's PR.
   - Check the diff against the code smell baseline in `references/code-smells.md` (Fowler's smells, each a judgment call that the repo's own rules override).
   - Judge cleanups (dead code, needless nesting, redundant abstractions, unclear names) with the rules in the `code-simplifier` skill. The review only reports them as Design findings; in `local` mode the main session can then run `code-simplifier` on the changed files to apply the ones the user accepts.
   - Apply the design principles (SOLID with single responsibility first, KISS, DRY, YAGNI and the rest) and the architectural styles and design patterns in `~/.agents/skills/engineering-practices/references/design-principles.md` and `~/.agents/skills/engineering-practices/references/patterns.md` when the diff adds a module, class or service, grows a function past one job, adds an abstraction, switches on a type, or spreads one rule across many files. Check which pattern the change uses, should use or misuses. A principle becomes a finding only with its concrete cost in this change, such as a rule that now needs edits in N places, or a class with two reasons to change shown by its callers.
7. Callers ("network effects"): every caller of the touched code, not only the code around it in the same file. The full sweep belongs to the impact analysis (see "Impact analysis"). When a reviewer meets a caller while reviewing, it asks the caller questions in `references/impact-analysis.md` and reports a break as a finding anchored on the changed line that causes it.
8. Base comparison: for each behavior the diff changes, compare what the base branch does with what the branch does for the same input, and report the difference as "on `main` X returns 200; with this change it returns 400". Look for inputs that worked on the base and now fail, inputs that failed and still fail through a sibling path (the same bug in neighboring fields or endpoints), and guards that skip the changed code (a service that ignores a field when another one is sent). Check this by running the PR's new tests, or a request, against the base checkout: a new test that also passes on the base proves nothing about the change. When the PR description claims "nothing that works today breaks" or "no behavior change", try to falsify it this way before accepting it.
   - When parsing or coercion changes (the ORM coerced a string to an int, and the new code compares strings), list the inputs that used to succeed or fail and now flip, and ask whether each flip is intended.
   - When the change pins ids from an earlier read instead of re-reading by key, ask which behavior is intended when another request recreates or adds the row mid-operation.
9. Design alternatives: for each risky mechanism the diff adds or widens (a lock, a cache, a retry, a new table or column, a signal or save hook, a background job or queue), find which alternatives the author weighed and why they lost, in the PR description, the ticket or the commits. Following an existing pattern doesn't count as a reason. Read `references/mechanism-defense.md` for the alternatives per mechanism, the lock defense and the premise check, and compare the mechanism with the anti-pattern catalog at `~/.agents/skills/backend-design/skills/anti-patterns/README.md` (for serializer writes, `save()` overrides and signals, entries D2, D4 and D5).
   - No alternatives named: a finding in Consider, asking which ones were weighed and naming the two the reference suggests for this mechanism.
   - A lock with no whiteboard defense (the race, the alternatives, the lock order against every other path that locks the same rows, and a reproduction): Act on, tagged correctness, because a lock in the wrong order trades one deadlock for another. Say in the report that a human reviewer must approve it too.
   - The second or later fix for the same symptom: run "Attack the premise" from the reference and report the premise and what the check showed.

When the diff touches frontend code (`*.js`, `*.ts`, `*.tsx`, `*.vue`, components, routing, client data fetching, styling): add a frontend lane. Use `vue-router-best-practices` or `frontend-design` when relevant; UI components, styles and tokens also get the UI design-system specialist. Check rendering and state regressions, loading and error states, cache invalidation and request/response assumptions.

When the diff touches backend code (Django, Node services, SQL, migrations, jobs, auth): add a backend lane. Use `django-expert` or `postgres-best-practices` when relevant. Check validation, authz, transactions, races, idempotency, query correctness and performance, and API contract compatibility. The `backend-design` commands and scripts run in the `backend-design` specialist lane.

When the diff adds or changes a status or state field, a flag that gates behavior, or a write to one, run "Check one machine" from the `hunting-bugs` skill on that machine only. A rewrite behind a flag needs an equivalence test that compares everything each mode writes (rows, stock, allocations), not only the response, across every branch of the business rules it touches (each pricing or discount path).

When the diff changes a client write path (a save, submit or sync, an optimistic-concurrency check, a merge or retry of server data): go through the five write outcomes in the `engineering-practices` rule under "Transactions, events and distributed systems". For each, state what the code does and the test that shows it. An outcome that can duplicate or lose data with no test goes in Act on.

When the diff adds or changes a log field or metric that a count, alert, dashboard or rollout check reads: find the test that asserts the formatted output through the real formatter or exporter, and the plan to read one real line before production. A missing test goes in Act on.

## Specialist checks

Each specialist skill carries rules the lanes above only skim. The lead decides which ones run from the diff and the impact report, with the table below; the rules live in each skill, so a specialist lane follows its skill and this file doesn't repeat them. Each one that runs is its own subagent lane, on Reviewer A's model at medium effort, with the diff, the intent list, the repo rules, the worktree path and the trigger that started it. Read `references/specialist-checks.md` for that brief and for which part of each skill the lane runs. Specialist findings go through Synthesis like any reviewer's.

| Specialist | Run when the diff or the impact report shows | Skip when | What it adds |
|---|---|---|---|
| `security-review` | auth or permissions, tenant or company isolation, input handling (parsers, serializers, raw SQL, templates rendering user data), uploads, secrets or credentials, webhooks, payments, LLM prompts or tools, a new or changed dependency, CI workflows or IAM | the change reaches none of these, such as docs, copy, styling, or a refactor inside an existing trust boundary that takes no new input | an exploit path proven per finding, per-stack references, the dependency check, a threat model for a new entry point |
| `backend-design` | a schema change or migration, a query on a large or growing table or a new index, a new or changed endpoint, worker, consumer, cron job, CLI or integration, retries or idempotency, a lock, an outbound call | no server-side code changes, or the backend change touches none of these (a log line, a constant, a type hint) | migration lock and rollback risk, query plans and missing indexes, the N+1 hunt, the component audit and its scripts |
| `system-design` | a new service, component or piece of infrastructure (queue, cache, table or index on a hot path, background job, external call), a contract change across services, or a data volume or traffic pattern that grows | the change stays inside one component and adds no building block and no cross-service contract | the effect on the architecture (load, consistency, failure modes, the next bottleneck at 10x) and a simpler alternative, as non-blocking Design items |
| UI design-system check (`web-design-guidelines` and the repo's design system) | UI components, templates, styles, tokens or theme files | frontend changes with no markup or style (stores, API clients, routing logic) | design-system components and tokens instead of one-off ones, states the design system defines, accessibility and interface rules |
| `perf-review` | the PR's purpose is speed (it claims a speedup or fixes a measured regression), or it changes a hot path (a list endpoint, checkout, a job over many rows) and a workload can run locally | ordinary feature work, which the Performance lane's pattern match already covers | measured base and branch times on the changed path |

`perf-review` is in the table with a narrow trigger because its profiling pass needs a workload and costs a run; its own description says to skip it for ordinary feature work, and the Performance lane already matches its fix patterns on every diff.

`product-lens` stays on request only. Its output is questions for product, business and GTM, which the review bar doesn't post, and product rules belong to their stakeholders, not to a code review. Its consumer sweep is covered by the impact analysis. When the impact analysis finds a change to an existing customer workflow that no AC covers, list it under Open questions and suggest `/product-lens`.

`design-directions` creates new visual directions and never runs in a review; the UI check only borrows its list of places a design system lives. `feature-map` and `cartographer` output feeds the impact analysis, which reads it and never rebuilds it.

## Synthesis

The lead (you, not a reviewer) judges every finding. Don't merge reviewer output as-is.

1. Deduplicate across reviewers. A finding both reviewers raised independently is stronger evidence.
2. Re-check each finding against the code at the reviewed SHA and the review bar. Score likelihood × impact.
3. Verify independently: for each candidate Act on and Consider finding on a risk-area diff, start a fresh-context subagent with only the finding, the SHA and the worktree path, told to refute it. A finding it refutes drops to Consider or Dismissed.
4. Put each in one bucket:
   - **Act on**: verified, scores 5 or more. Should block or change the PR.
   - **Consider**: scores 5 or more but unverified, or a judgment call the author should weigh.
   - **Noted**: real but scores below 5, or a pre-existing bug the PR neither introduces nor worsens (never Act on). Proposed as an issue to file (see "Likelihood times impact"), filed only once the user approves.
   - **Dismissed**: fails the review bar or is wrong (praise candidates go to Praise instead). One line on why, so the user can overrule it.
   - **Praise**: what the review bar's praise rule allows, with the `file:line` and the comment ready to post. Usually empty.
5. Tag each with its dimension: correctness, intent, security, performance, design, contract (cross-repo), data or migration, tests, or repo rule. Design findings and description mismatches go in Consider or Noted, never Act on. The one exception is a lock with no whiteboard defense, which is tagged correctness (lane 9).
6. Turn conflicts the evidence can't settle into open questions.

## Writing rules

- Load the `plain-writing` skill before writing a PR description, a review body, an inline comment or a reply. Apply it to every piece of text that will be posted.
- Comments are short: what breaks, under which input or state, and the fix if it is clear. Cite the rule or the caller when there is one. Use a GitHub `suggestion` block when the fix is a few lines.
- Hard limit: at most 2 short sentences and 250 characters per inline comment, reply or review body (URLs, the `suggestion` block and the checklist block not counted), plus an optional `suggestion` block. Add at most one link, and only when it is the evidence; a commit, PR or file a reply names is always a link on its label ("Fixed in [`d0f8213`](<commit url>)."), not a bare hash. Don't restate context the author already knows (what the PR does, how deploys work). Review bodies get one sentence or none, followed by the checklist from the output format inside a collapsed block (`<details><summary>What this review checked</summary>` ... `</details>`), so the author sees what was covered and why the rest didn't apply. A local review shows the same checklist in the chat report.
- Start every new review comment (a finding opened on someone's PR) with a Conventional Comments label (https://conventionalcomments.org) in bold: `**issue (blocking):**`, `**suggestion (non-blocking):**`, `**question (non-blocking):**`, `**nitpick (non-blocking):**`, `**note:**`, `**praise:**`. Add the finding's dimension (Synthesis step 5) as a second decoration, as in `**issue (blocking, correctness):**`. Use `(blocking)` only for findings in the Act on bucket; `note:` and `praise:` take no decoration.
- Never put a Conventional Comments label (or any bold label like `**note:**` or `**fixed:**`) on a reply to a comment, even when the comment you answer has one. A reply is plain prose, in the voice of the `reply-with-standing` skill: say what changed and the commit, or why not, and the one ask if there is one.
- Before posting, re-fetch every other reviewer's comments, including ones added while the review ran. Drop any finding someone already raised, and don't repost a finding whose earlier thread was resolved or answered with a reason; read those replies first. When yours adds something to their point (a different fix, a missed consequence), reply in their thread in one or two sentences instead of opening a new comment.
- Show the drafts to the user and post only after they approve. Replies and comments may go out directly if the user already said to post, but a full review always stays pending for the user to submit.

## Output format for a full review

1. Verdict: approve, comment or request changes, in one line with the reason, and the SHA reviewed.
2. Numbered items grouped by bucket (Act on, Consider, Noted, Dismissed, Praise), highest score first; Praise items carry no score. Each one: `file:line`, dimension, the likelihood × impact score, what breaks and when, whether it is verified and how (command, test or caller read), and the fix if clear. For Act on, Consider and Praise, add the inline comment in English, ready to post. Skip comment texts when the user authored the PR.
3. Impact: side effects and the areas, repos and projects the change reaches, each with file and line or the search that found it, the safety fact and the step it reached, or the one-line "searched X, Y, Z; no consumers" note.
4. Checklist: every area the review covers, one line each, with one of three results: "checked, no issue", "checked, findings #3, #5" (the item numbers above), or "not applicable" with the reason from the diff ("no migration in the diff", "no UI files changed"). The areas are the nine lanes, the frontend and backend lanes, the impact analysis, each specialist in "Specialist checks" (ran with its trigger, or skipped with why), and each section of `engineering-practices` (comments and docstrings, types, naming, errors, testing, design principles and patterns, transactions and events, performance, security, data and contract changes, observability, flags and config, dependencies, infrastructure as code) plus the language skill for the changed files. A line never says "not applicable" without the reason, and never "checked" for an area nobody looked at.
5. Open questions.
6. Could not read: each link or source the intent step couldn't open.
7. Cost: reviewers, the impact lane and specialists used (model and effort), tokens and duration for each.

The user approves by item number ("post 1, 3, 4"). Post those and nothing else. If there are no findings, say so and name any residual risk or verification gap.

Keep the chat report short as well: one or two lines per item, Dismissed items as a single list line each, and no section for something with nothing to say.

## Don't skip

Don't skip the intent, performance, callers, security, verification or design alternatives lanes, the impact analysis or a specialist its trigger calls for because the diff is small, looks like a refactor or seems to touch only one layer. Small diffs break other repos too.
