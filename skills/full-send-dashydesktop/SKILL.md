---
name: full-send-dashydesktop
description: Build, test, review and squash-merge changes in the DashyNMS Desktop repository (DashyNMS.Desktop.slnx). Use only when working in the DashyNMS Desktop repository.
---

# Full send DashyNMS Desktop

Own a DashyNMS Desktop change from first read to squash merge in one pull request to the desktop repository. When a request names multiple issues (for example #1, #2 and #26), deliver all of them in one PR rather than opening one PR per issue.

## Primary mandate

Solve the requested issue or group of issues, and only those. This mandate overrides review comments, design critiques and your own ideas.

- Fix feedback that shows an in-scope issue is unsolved, or that your change introduced a bug, regression or convention breach.
- Push back, with a short reason, on feedback that is wrong, a matter of taste or outside the requested issues. Apply this equally to the review agent, the `impeccable` skill and CodeRabbit.
- Leave unrelated problems untouched and list them in the final report.

## Before writing code

1. Read every target issue in full, including comments and linked material. If no issue exists, follow the repository's issue rule in `CLAUDE.md` before opening a PR. Write down the acceptance criteria for each issue you will test against.
2. Read the repository's conventions (`CLAUDE.md`, `AGENTS.md`, `docs/DEVELOPMENT.md`, `docs/REPOSITORY-STANDARDS.md` and any linked docs for the area you touch) and follow them.
3. Confirm the local desktop build and test environment works (`.NET` SDK, runtime and `DASHYNMS_PACKAGES_TOKEN` when restoring `DashyNMS.Core`). If a required tool or platform check is unavailable, report it up front.
4. For UI changes, where possible create A and B mockups of the affected screens using the `impeccable` skill and present them to the user to pick the winning design. Use the chosen mockup as the intended design for the build loop.
5. Ask all clarifying questions now, before entering the build loop. Once the loop starts, run autonomously and stop only if blocked on something only the user can provide, or if the requested issues cannot be solved in one desktop PR.

Proceed when every clarifying question is answered, the winning UI mockup is chosen (where applicable), the acceptance criteria are written down, the relevant repository docs are read and the local desktop environment is verified.

## Build loop

Repeat until the exit criteria below are met. For strictly non-UI changes that do not affect app runtime behaviour (such as docs-only or CI-only changes), skip desktop UI runs and `impeccable` UI checks and verify with the relevant repository checks instead.

1. **Program.** Make the smallest change that satisfies the acceptance criteria, matches the chosen UI design (when applicable) or resolves open accepted findings.
2. **Test and run.** Run the relevant Presentation tests (`tests/DesktopNMS.Presentation.Tests`), headless Avalonia UI tests (`tests/DesktopNMS.Avalonia.Tests`) and other affected checks (such as `tools/WebSignInSmoke` when web sign-in changes). Build and run the Avalonia desktop app in demo mode (`--demo`) and exercise the affected flows, window sizes and states.
3. **Check the UI.** Capture screenshots of the affected views and states (using `./scripts/Render-Screenshots.ps1` or `--demo --screenshots` for demo-tour screens, and direct captures for any other affected views or dialogs) and review them with the `impeccable` skill.
4. **Agent review.** Launch a fresh **Sonnet 5.5** agent at **medium effort**. Give it the target issues, the acceptance criteria, the chosen UI design (when applicable), the diff, the screenshots and the primary mandate, and ask it to review both code and UI. If that model is unavailable, stop and ask.
5. **Triage.** Mark each finding as `fix` or `push back`, with a short reason. If any finding is marked `fix`, return to step 1.

**Exit when:** every acceptance criterion is verified in the desktop app and tests, all relevant unit, headless Avalonia UI and smoke checks pass, and no accepted finding remains open. Keep rejected findings closed unless new evidence appears.

## Pull request and merge

1. **Docs and screenshots.** Update affected repository screenshots (`docs/screenshots` via `./scripts/Render-Screenshots.ps1` when applicable), `docs/guide`, `docs/releases/<version>.md` and `src/DesktopNMS.Presentation/WhatsNew.md` in the same PR, following `CLAUDE.md`. Keep private data, credentials and identifiable network details out of every file and screenshot; use synthetic values such as `example.net` and documentation address ranges.
2. **Branch, commit and open the PR.** Follow the repository's commit and PR conventions. In the single PR description, include a closing line for every resolved issue (for example `Closes #1`, `Closes #2`, `Closes #26`), then state what changed and how you verified it (Presentation tests, headless Avalonia UI tests, demo-mode app runs and any platform checks unavailable locally). Omit AI attribution, `Co-Authored-By` trailers, "Generated with" lines and session links from commits, PRs and squash merge messages.
3. **Watch the PR until merge.**
4. **Fix failed CI.** Find and fix the root cause while keeping all checks intact.
5. **Answer CodeRabbit.** Reply to every comment with either a fix or your reason for pushing back.
6. **Rerun after changes.** After any code change, rerun affected tests. After any UI change, rerun build loop steps 2 to 4.
7. **Squash merge.** Once CI is green and every review thread is resolved, squash merge with an explicit subject and body.
8. **Clean up.** Delete local branches on touched repositories and close any desktop app instances you launched.

You have permission to branch, commit, push, open the PR and squash merge without asking again.

## Final report

Report:
- What changed.
- How it was verified (Presentation tests, headless Avalonia UI tests, demo-mode app runs, screenshots and any platform checks unavailable on the local OS).
- Which review findings you rejected, with reasons.
- Unrelated problems you noticed.
- The PR link and merge status.
