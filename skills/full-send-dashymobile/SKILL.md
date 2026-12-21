---
name: full-send-dashymobile
description: Build, simulate, review and squash-merge changes in the DashyNMS Mobile repository (DashyNMS.Mobile.slnx). Use only when working in the DashyNMS Mobile repository.
---

# Full send DashyNMS Mobile

Own a DashyNMS Mobile change from first read to squash merge in one pull request to the mobile repository. When a request names multiple issues (for example #1, #2 and #26), deliver all of them in one PR rather than opening one PR per issue.

## Primary mandate

Solve the requested issue or group of issues, and only those. This mandate overrides review comments, design critiques and your own ideas.

- Fix feedback that shows an in-scope issue is unsolved, or that your change introduced a bug, regression or convention breach.
- Push back, with a short reason, on feedback that is wrong, a matter of taste or outside the requested issues. Apply this equally to the review agent, the `impeccable` skill and CodeRabbit.
- Leave unrelated problems untouched and list them in the final report.

## Before writing code

1. Read every target issue in full, including comments and linked material. If no issue exists, follow the repository's issue rule in `CLAUDE.md` before opening a PR. Write down the acceptance criteria for each issue you will test against.
2. Read the repository's conventions (`CLAUDE.md`, `AGENTS.md`, `docs/DEVELOPMENT.md`, `docs/DESIGN.md` and any linked docs for the area you touch) and follow them.
3. Verify that these simulators exist on this machine: **iPhone Duo**, **iPhone 18 Pro** and **iPad (A16)**. If any is missing, stop and report it rather than substituting another device.
4. For UI changes, where possible create A and B mockups of the affected screens using the `impeccable` skill and present them to the user to pick the winning design. Use the chosen mockup as the intended design for the build loop.
5. Ask all clarifying questions now, before entering the build loop. Once the loop starts, run autonomously and stop only if blocked on something only the user can provide, or if the requested issues cannot be solved in one mobile PR.

Proceed when every clarifying question is answered, the winning UI mockup is chosen (where applicable), the acceptance criteria are written down, the relevant repository docs are read and all three simulators are confirmed present.

## Build loop

Repeat until the exit criteria below are met. For strictly non-UI changes that do not affect app runtime behaviour (such as docs-only or CI-only changes), skip simulator runs and `impeccable` UI checks and verify with the relevant repository checks instead.

1. **Program.** Make the smallest change that satisfies the acceptance criteria, matches the chosen UI design (when applicable) or resolves open accepted findings.
2. **Test and simulate.** Run the relevant tests and checks. Build and run the app on all three simulators and exercise the affected flows, using the device tools when available. On **iPhone Duo**, test all four poses: outside portrait, outside landscape, inside portrait and inside landscape.
3. **Check the UI.** Capture screenshots of the affected screens on all three simulators, including all four **iPhone Duo** poses, and review them with the `impeccable` skill.
4. **Agent review.** Launch a fresh **Sonnet 5.6** agent at **medium effort**. Give it the target issues, the acceptance criteria, the chosen UI design (when applicable), the diff, the screenshots and the primary mandate, and ask it to review both code and UI. If that model is unavailable, stop and ask.
5. **Triage.** Mark each finding as `fix` or `push back`, with a short reason. If any finding is marked `fix`, return to step 1.

**Exit when:** every acceptance criterion is verified on all three simulators (including all four iPhone Duo poses), relevant tests and checks pass, and no accepted finding remains open. Keep rejected findings closed unless new evidence appears.

## Pull request and merge

1. **Docs and screenshots.** Update affected repository screenshots, `docs/guide`, `docs/releases/<version>.md` and `src/DashyNMS.Mobile.Shared/WhatsNew.md` in the same PR, following `CLAUDE.md`. Keep private data, credentials and identifiable network details out of every file and screenshot; use synthetic values such as `example.net` and documentation address ranges.
2. **Branch, commit and open the PR.** Follow the repository's commit and PR conventions. In the single PR description, include a closing line for every resolved issue (for example `Closes #1`, `Closes #2`, `Closes #26`), then state what changed and how you verified it on each simulator and iPhone Duo pose. Omit AI attribution, `Co-Authored-By` trailers, "Generated with" lines and session links from commits, PRs and squash merge messages.
3. **Watch the PR until merge.**
4. **Fix failed CI.** Find and fix the root cause while keeping all checks intact.
5. **Answer CodeRabbit.** Reply to every comment with either a fix or your reason for pushing back.
6. **Rerun after changes.** After any code change, rerun affected tests. After any UI change, rerun build loop steps 2 to 4.
7. **Squash merge.** Once CI is green and every review thread is resolved, squash merge with an explicit subject and body.
8. **Clean up.** Delete local branches on touched repositories and close any simulators you booted.

You have permission to branch, commit, push, open the PR and squash merge without asking again.

## Final report

Report:
- What changed.
- How each simulator verified the change, including all four iPhone Duo poses.
- Which review findings you rejected, with reasons.
- Unrelated problems you noticed.
- The PR link and merge status.
