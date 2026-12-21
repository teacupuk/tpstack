---
name: full-send
description: Take a change in any repository from first read to squash merge, with build, verification, agent review and CI.
disable-model-invocation: true
---

# Full send

Own a change from first read to squash merge in one pull request. When a request names multiple issues (for example #1, #2 and #26), deliver all of them in one PR. If the repository has its own `full-send-*` skill, use that instead.

Use the `repo-workflow` skill for branches, titles, commits, PR text and merge conventions. The repository's own rules take precedence over it and over this skill's defaults.

## Primary mandate

Solve the requested change, and only that. This mandate overrides review comments, design critiques and your own ideas.

- Fix feedback that shows the request is unmet, or that your change introduced a bug, regression or convention breach.
- Push back, with a short reason, on feedback that is wrong, a matter of taste or outside the request. Apply this equally to the review agent, the `impeccable` skill, review bots and human reviewers.
- Leave unrelated problems untouched and list them in the final report.

## Before writing code

1. Read the request and every target issue in full, including comments and linked material. If no issue exists, follow the repository's issue rule. Write down the acceptance criteria you will test against.
2. Read the repository's conventions (`CLAUDE.md`, `AGENTS.md`, contribution and developer docs, and any linked docs for the area you touch).
3. Work out the **verification plan** from those docs, the CI configuration and the project files: the build, test and lint commands, how to run the software, and every target it must be checked on (platforms, devices, browsers, window sizes, poses). Confirm the tools and targets exist on this machine. If one is missing, report it and ask before substituting or skipping it.
4. For UI changes, where possible create A and B mockups of the affected screens using the `impeccable` skill and present them to the user to pick the winning design.
5. Ask all clarifying questions now. After this, run autonomously and stop only if blocked on something only the user can provide, or if the request cannot be solved in one PR in this repository.

Proceed when every clarifying question is answered, the winning mockup is chosen (where applicable), the acceptance criteria and verification plan are written down and the tools and targets are confirmed.

## Build loop

Repeat until the exit criteria are met. For changes that do not affect runtime behaviour (such as docs-only or CI-only changes), run the relevant repository checks and skip running the software and UI checks.

1. **Program.** Make the smallest change that satisfies the acceptance criteria, matches the chosen design (when applicable) or resolves open accepted findings.
2. **Test and run.** Run the tests and checks in the verification plan. Run the software on every target and exercise the affected flows and states, using synthetic or demo data.
3. **Check the UI.** For UI changes, capture screenshots of the affected screens on every target and review them with the `impeccable` skill.
4. **Agent review.** Launch a fresh **Sonnet 5.6** agent at **medium effort**. Give it the request and issues, the acceptance criteria, the chosen design, the diff, the test results, any screenshots and the primary mandate. If that model is unavailable, stop and ask.
5. **Triage.** Mark each finding as `fix` or `push back`, with a short reason. If any finding is marked `fix`, return to step 1.

**Exit when:** every acceptance criterion is verified on every target in the verification plan, relevant tests and checks pass, and no accepted finding remains open. Keep rejected findings closed unless new evidence appears.

## Pull request and merge

1. **Docs.** Update affected documentation, screenshots and release notes in the same PR, following the repository's conventions. Keep credentials, private data and identifiable network details out of every file and screenshot.
2. **Branch, commit and open the PR.** Include a closing line for every resolved issue, then state what changed, how you verified it on each target and what remains unverified. Omit AI attribution, `Co-Authored-By` trailers, "Generated with" lines and session links from commits, PRs and squash merge messages.
3. **Watch the PR until merge.**
4. **Fix failed CI.** Find and fix the root cause while keeping all checks intact.
5. **Answer reviewers.** Reply to every comment with either a fix or your reason for pushing back.
6. **Rerun after changes.** After any code change, rerun affected tests. After any UI change, rerun build loop steps 2 to 4.
7. **Squash merge.** Once CI is green, required approvals are in and every review thread is resolved, squash merge with an explicit subject and body. Use another merge method only where the repository requires it. If branch protection needs an approval you cannot obtain, leave the PR open and report it.
8. **Clean up.** Delete the local branches you created and close any apps, servers and simulators you started.

Invoking this skill gives permission to branch, commit, push, open the PR and squash merge without asking again. Releases, tags and deployments stay outside that permission; if merging would trigger one, ask first.

## Final report

Report:
- What changed.
- How each target verified the change, and anything left unverified.
- Which review findings you rejected, with reasons.
- Unrelated problems you noticed.
- The PR link and merge status.
