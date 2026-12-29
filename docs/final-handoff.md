# Project Pulse final handoff

Project Pulse is a static dashboard for Mona's team. It shows each project as a card with the project's owner, status, priority, recent activity, and an optional summary.

## Files

| File | Owner | Contents |
| --- | --- | --- |
| `app/index.html` | Coder | Markup, the "Project Pulse" title, and an inline script that loads the data and renders the cards |
| `app/styles.css` | Designer | All visual design: layout, cards, badges, responsive grid, focus, and contrast |
| `app/project-data.json` | Coder | Five sample projects that cover every status and priority value |
| `.vscode/launch.json` | Coder | The launch configuration named "Run Project Pulse Dashboard" |
| `docs/project-pulse-plan.md` | Planner wrote it, Coder saved it | The implementation plan |

## Agent team

- **Orchestrator** coordinated the work, split it into phases, and gave each agent a clear file scope. It approved these contract changes:
  - Status and priority badges are direct children of each card, with the labels "Status:" and "Priority:" so the meaning never depends on color.
  - The message box uses the classes `dashboard__message--error` and `dashboard__message--empty`.
  - The project grid uses `role="list"`, so screen readers still treat it as a list after `list-style: none` removes the bullets.
- **Planner** wrote the implementation plan. The plan covers file ownership, the shared class contract, the data schema, the build order, edge cases, and the validation checks.
- **Designer** owned `app/styles.css` and reviewed the finished page against the contract. During that review, it added a rule that hides the message box when the box has the `hidden` attribute. Without that rule, `display: flex` would keep the box visible.
- **Coder** owned `app/project-data.json`, `app/index.html`, and `.vscode/launch.json`. It also saved the plan to `docs/project-pulse-plan.md` and ran the automated validation.

## Automated validation results

Checks 1 to 8 come from "Validation expectations" in the plan. All commands ran from the repository root.

| # | Check | Result |
| --- | --- | --- |
| 1 | `python3 -m json.tool app/project-data.json` | Pass |
| 2 | `python3 -m json.tool .vscode/launch.json` | Pass |
| 3 | `python3 -m json.tool .vscode/tasks.json` succeeds, and `git diff -- .vscode/tasks.json` is empty | Pass |
| 4 | `projects` array exists, and all 5 items have `name`, `owner`, `status`, `recentActivity`, and `priority` | Pass |
| 5 | `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, and `priority` | Pass |
| 6 | `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow` | Pass |
| 7 | `.vscode/launch.json` contains the launch name, `"cwd": "${workspaceFolder}/app"`, `python3 -m http.server 5500`, `serverReadyAction`, and `http://localhost:%s/index.html` | Pass |
| 8 | Smoke test on port 5500 | Pass, with a note (see below) |

Note on check 8: Port 5500 was already in use before validation began. A `python3 -m http.server 5500` process was running from `app/` in a VS Code integrated terminal, probably started from the launch configuration. A temporary server could not start (`OSError: [Errno 98] Address already in use`), so the smoke test ran against the server that was already running:

- `GET /index.html` returned HTTP 200 and matched `app/index.html` byte for byte.
- `GET /project-data.json` returned HTTP 200 with type `application/json`, parsed as valid JSON, and matched the file on disk.
- `GET /styles.css` returned HTTP 200.

The existing server was not stopped because the validation did not start it. Port 5500 is still in use by that process. Stop it from its terminal when you are done.

No manual browser checks have been done yet.

## Learner handoff

### How to run the dashboard

1. Open **Run and Debug** in VS Code.
2. Choose **Run Project Pulse Dashboard** and start it.
3. The launch configuration runs `python3 -m http.server 5500` from `app/` and opens `http://localhost:5500/index.html`.
4. To stop the server, press Ctrl+C in its terminal or stop the debug session.

If the browser does not open, use the **Ports** panel to open port 5500. Then add `/index.html` to the URL if needed.

### Manual checks still to do

These are checks 9 to 13 from the plan. None of them have been done yet.

- [ ] 9. **Run Project Pulse Dashboard** opens `/index.html` and shows the dashboard, not a directory listing.
- [ ] 10. All five projects show as cards with visible status and priority badges, the owner, and the recent activity.
- [ ] 11. The grid shows one column in a narrow window and several columns in a wide window.
- [ ] 12. Keyboard focus is visible, the badges can be read without relying on color, and the page works at 200% zoom.
- [ ] 13. Temporarily breaking `app/project-data.json`, or opening the page with `file://`, shows the error message instead of a blank page. Restore the file afterward.

Check 14 is that no agent staged, committed, or pushed. No agent did, and git is still yours to control.

### Known risks

- **Port 5500 conflicts.** If another server is already using 5500, including the Live Server extension or a previous run, the new server cannot start. Stop the other server first. Port 5500 is in use now (see the validation note).
- **Codespaces popup blocker or the Ports panel.** `openExternally` may be blocked by a popup blocker. If it is, open port 5500 from the **Ports** panel.
- **The launch setup has not been tested in VS Code.** The JSON is valid and has every key the plan requires. Whether `node-terminal` with `serverReadyAction` opens the browser in this Codespace has not been confirmed. Manual check 9 covers this.
- **Stale cache.** After editing the data or styles, the browser may show old content. A hard reload (Ctrl+Shift+R) fixes it.

### Open questions from the plan

1. Are the labels `On track`, `At risk`, `Blocked`, `Done` and `High`, `Medium`, `Low` correct, or does Mona's team use different ones?
2. Should `recentActivity` stay as free text, or should it include a date so cards can be sorted?
3. Should `summary` be required for every project? It is optional now, and one sample project has no summary.
4. Should cards stay in data order, or be sorted by priority or status?
5. Does the `node-terminal` launch type open the browser here? If not, a fallback is `"action": "debugWithChrome"` or the **Ports** panel.
6. Should the dashboard add a summary row with counts, such as "3 on track, 1 blocked"? This is out of scope for now.

### Documentation follow-ups (not fixed)

- `docs/project-pulse-plan.md` lists the Orchestrator as the owner of the plan file and of Phase 0, but the Coder saved it.
- The "Shared contract" section in the plan does not list the approved changes: badge labels, the `dashboard__message--error` and `--empty` classes, and `role="list"`.
- A comment in `app/styles.css` still calls the message modifier classes "optional" and "not required by the contract". Its `data-state` selectors are not used by `app/index.html`. This does not affect behavior.
