# Project Pulse implementation plan

## Summary

Project Pulse is a small static dashboard for Mona's team. It shows each project's name, owner, status, recent activity, priority, and a short summary as polished, responsive project cards with status and priority badges.

The app has three files in `app/`. A VS Code launch configuration in `.vscode/launch.json` serves the `app/` folder and opens the dashboard. The Orchestrator coordinates, the Designer owns the visual layer, and the Coder owns markup, data, rendering, and launch configuration. This plan fixes a shared CSS class contract up front so the Designer and Coder can work in parallel without editing each other's files.

Sources read: `README.md`, `.github/project-pulse-brief.md`, `docs/agent-team.md`, `.github/agents/*.agent.md`, `.github/steps/2-step.md` to `4-step.md`, `.github/workflows/2-step.yml` and `3-step.yml`, `.vscode/tasks.json`, and `.devcontainer/devcontainer.json`. The `app/` folder is currently empty.

## File assignments

Each file has exactly one owner. No other agent edits it.

| File | Owner | Purpose |
| --- | --- | --- |
| `app/styles.css` | **Designer** | All visual design: layout, cards, badges, spacing, typography, responsive rules, focus and contrast. |
| `app/index.html` | **Coder** | Semantic markup, the "Project Pulse" title, the link to `styles.css`, and an inline script that loads `project-data.json` and renders `.project-card` elements. |
| `app/project-data.json` | **Coder** | Sample project data under a top-level `projects` array. |
| `.vscode/launch.json` | **Coder** | The "Run Project Pulse Dashboard" launch configuration. |
| `docs/project-pulse-plan.md` | Orchestrator | Saves this plan. |
| `.vscode/tasks.json` | Nobody | Do not modify. It runs the folder-open Copilot CLI task. |

No separate JavaScript file is planned. Rendering logic stays inline in `app/index.html`, so the file list stays limited to what the exercise checks.

## Shared contract (fixed before work starts)

Both agents build against this contract. If the Designer wants to change it, the Orchestrator must approve and pass the change to the Coder before the Coder writes `app/index.html`.

### Data schema (`app/project-data.json`)

- Top-level object: `{ "projects": [ ... ] }`.
- Required fields for each project, all strings:
  - `name`
  - `owner`
  - `status`
  - `recentActivity`
  - `priority`
- Optional field: `summary` (string). This is the short, contributor-friendly summary from the brief.
- Allowed `status` values: `On track`, `At risk`, `Blocked`, `Done`.
- Allowed `priority` values: `High`, `Medium`, `Low`.
- Include 4 to 6 projects that cover every status value and every priority value.

### Markup and CSS hooks

- `main.dashboard`: the page container. This is a required hook.
- `header.dashboard__header`: holds `h1.dashboard__title` with the exact text "Project Pulse" and `p.dashboard__subtitle`.
- `p.dashboard__message` with `role="status"`: shows loading, empty, and error states.
- `ul.project-grid`: the list of cards. Each `li` contains one `article.project-card`. This is a required hook.
- Inside each card:
  - `h2.project-card__name`
  - `p.project-card__owner`
  - `span.status-badge` plus a modifier: `status-badge--on-track`, `--at-risk`, `--blocked`, `--done`, or `--unknown`
  - `span.priority-badge` plus a modifier: `priority-badge--high`, `--medium`, `--low`, or `--unknown`
  - `p.project-card__activity`
  - `p.project-card__summary` (only when `summary` exists)
- Modifier rule: lowercase the value and replace spaces with hyphens. Any value outside the allowed list gets the `--unknown` modifier.

## Ordered implementation steps

### Phase 0: Save the plan (Orchestrator)

1. Save this plan as `docs/project-pulse-plan.md`.

### Phase 1: Build in parallel (Designer and Coder)

**Step 1A: Designer writes `app/styles.css`**

- Make it look like a polished dashboard, not a plain page.
- Include `.dashboard` and `.project-card` selectors.
- Use `border-radius` and `box-shadow` on the cards.
- Use a responsive grid: one column on narrow screens, more columns as the screen gets wider. For example, `repeat(auto-fill, minmax(280px, 1fr))`.
- Give each status and priority modifier its own color. The badge text must still name the value, so color is never the only signal.
- Make sure text and badges have at least WCAG AA contrast.
- Add a visible focus style.
- Respect `prefers-reduced-motion` for any hover effects.
- Make long text wrap without overflowing the card.
- Style `.dashboard__message` so loading and error states are easy to read.
- Report back: design decisions, tradeoffs, and any contract change requests.

**Step 1B: Coder writes `app/project-data.json`, then `.vscode/launch.json`**

- `app/project-data.json`: strict JSON that follows the data schema above.
- `.vscode/launch.json`: strict JSON with no comments and no trailing commas. It must contain:

| Key | Value |
| --- | --- |
| `version` | `"0.2.0"` |
| `name` | `"Run Project Pulse Dashboard"` |
| `type` | `"node-terminal"` (runs a shell command in the integrated terminal) |
| `request` | `"launch"` |
| `command` | `"python3 -m http.server 5500"` |
| `cwd` | `"${workspaceFolder}/app"` |
| `serverReadyAction.pattern` | `"Serving HTTP on .* port ([0-9]+)"` |
| `serverReadyAction.uriFormat` | `"http://localhost:%s/index.html"` |
| `serverReadyAction.action` | `"openExternally"` |

**Step 2: Coder writes `app/index.html`**

This starts after Step 1B's data file is done. It does not need to wait for Step 1A.

- Include `<!doctype html>`, `lang="en"`, the viewport meta tag, and `<title>Project Pulse</title>`.
- Link the stylesheet with `<link rel="stylesheet" href="styles.css">`. Use a relative path with no leading slash.
- Use the markup contract above, with an `h1` that reads "Project Pulse".
- Use an inline script that:
  - calls `fetch("project-data.json")`
  - checks `response.ok`
  - parses the JSON
  - checks that `projects` is an array
  - renders one `.project-card` per project, reading `status`, `recentActivity`, and `priority` by those property names
- Use `textContent` for all data values. Do not use `innerHTML` with data.
- Show clear messages in `.dashboard__message`:
  - "Loading projects…" while loading
  - "No projects to show yet." when the list is empty
  - a clear error when loading fails, including a hint to use **Run Project Pulse Dashboard** instead of opening the file directly
- Show "Not set" for any missing field.

### Phase 2: Integrate and review (sequential)

**Step 3:** Designer reviews the rendered page against the contract. The Designer may adjust only `app/styles.css`.

**Step 4:** If the Designer finds a markup gap, the Orchestrator sends it to the Coder, who fixes `app/index.html`. The Designer does not edit HTML.

### Phase 3: Validate (Coder runs the checks; Orchestrator confirms)

**Step 5:** Run the validation checks listed below and report the results. The Coder has the execute tool; the Orchestrator does not.

## Dependencies

- Phase 1 depends on Phase 0. Both agents need the shared contract in this plan.
- `app/index.html` depends on the data schema (`project-data.json` field names and the `projects` key) and on the class contract.
- `app/index.html` does not depend on the finished `app/styles.css`. It only needs the class names.
- `app/styles.css` depends only on the class contract, not on the finished HTML.
- `.vscode/launch.json` depends only on the `app/` folder path and on `index.html` being the entry file. It has no content dependency on the other files.
- Phase 2 depends on all four files existing.
- Phase 3 depends on Phase 2 being finished.

## Parallel work decisions

**Run in parallel:**

- Designer (Step 1A, `app/styles.css`) and Coder (Steps 1B and 2) run at the same time.
- This is safe because the two scopes do not overlap. Each file has one owner, and the shared contract removes the data dependency between styles and markup.

**Run sequentially:**

- **Phase 0 before Phase 1.** The contract must exist before either agent starts.
- **Inside the Coder's work:** `project-data.json`, then `launch.json`, then `index.html`. These run in order because one agent owns all three files and `index.html` reads the data schema. `launch.json` could go at any point, but keeping one order makes the Coder's report predictable.
- **Contract changes.** If the Designer asks for a contract change, the Coder waits on `app/index.html` until the Orchestrator approves the change and passes it on.
- **Phase 2 after Phase 1.** Reviewing the rendered page needs every file.
- **Phase 3 last.** Validation must check the final, integrated files.

## Edge cases to handle

- **Opening `index.html` directly (`file://`).** `fetch` fails here. Show a friendly error that points to the launch configuration.
- **Directory listing instead of the dashboard.** This happens if `cwd` is not `${workspaceFolder}/app` or if the URL leaves out `index.html`. Both must be set as in Step 1B.
- **Port 5500 already in use.** For example, the Live Server extension also uses 5500 by default. The server will fail to start. Note this in the handoff and stop other servers first.
- **Codespaces port forwarding.** `openExternally` should open the forwarded URL. A browser popup blocker may stop it. In that case, open port 5500 from the **Ports** panel.
- **`serverReadyAction` does not fire.** This can happen if Python's startup message is buffered or worded differently, for example `Serving HTTP on :: port 5500` on IPv6. The pattern `port ([0-9]+)` matches both IPv4 and IPv6 wording.
- **Invalid JSON.** VS Code accepts comments in `launch.json`, but `python3 -m json.tool` rejects them. Use no comments and no trailing commas in either JSON file.
- **Bad data.** A missing `projects` key, an empty array, missing fields, or unknown status or priority values must not break the page. Show a message, "Not set", or the `--unknown` badge.
- **Unsafe text.** Data containing HTML characters must render as plain text. Use `textContent`.
- **Long names or activity text.** Text must wrap and must not overflow the card.
- **Accessibility.**
  - Use one `h1` and an `h2` per card.
  - Use list semantics for the cards.
  - Make sure badge text is readable at 200% zoom.
  - Make sure the colors pass contrast checks.
  - Load and error messages must be announced through `role="status"`.
- **Stale data after edits.** Browser caching may show old data. A hard reload fixes it. Mention this in the handoff if it comes up.

## Validation expectations

Automated checks (Coder runs them from the repository root):

1. `python3 -m json.tool app/project-data.json` succeeds.
2. `python3 -m json.tool .vscode/launch.json` succeeds.
3. `python3 -m json.tool .vscode/tasks.json` still succeeds, and `tasks.json` is unchanged.
4. `app/project-data.json` has a top-level `projects` array. Every item has `name`, `owner`, `status`, `recentActivity`, and `priority`.
5. `app/index.html` contains all of these:
   - `Project Pulse`
   - `styles.css`
   - `project-data.json`
   - `project-card`
   - `status`
   - `recentActivity`
   - `priority`
6. `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
7. `.vscode/launch.json` contains all of these:
   - `Run Project Pulse Dashboard`
   - `"cwd": "${workspaceFolder}/app"`
   - `python3 -m http.server 5500`
   - `serverReadyAction`
   - `http://localhost:%s/index.html`
8. Smoke test with the server running from `app/`:
   - `curl -s http://localhost:5500/index.html` returns the Project Pulse HTML.
   - `curl -s http://localhost:5500/project-data.json` returns the JSON.
   - Stop the server afterward.

Manual checks (learner or Orchestrator):

9. **Run and Debug → Run Project Pulse Dashboard** opens a browser at `/index.html`. It shows the dashboard, not a directory listing.
10. Every project appears as a card with visible status and priority badges, the owner, and the recent activity.
11. The layout changes from one column on a narrow window to several columns on a wide window.
12. Keyboard focus is visible, badges are readable without color, and the page works at 200% zoom.
13. Temporarily breaking the data file, or opening the page through `file://`, shows the error message instead of a blank page. Restore the file afterward.
14. No agent stages, commits, or pushes. The learner handles git.

## Open questions

1. **Status and priority values.** Are `On track / At risk / Blocked / Done` and `High / Medium / Low` acceptable, or does Mona's team use different labels? The brief says "priority or risk level". This plan treats `At risk` and `Blocked` as risk signals.
2. **Format of `recentActivity`.** It is planned as a short text string, for example "Merged accessibility fixes, 2 days ago". Should it be a date instead, or include one, so cards can be sorted?
3. **`summary` field.** It is planned as optional. Should it be required for every project?
4. **Sort order.** Should cards appear in data order (the current plan), or sorted by priority or status?
5. **Launch type.** `node-terminal` with `serverReadyAction` is a common VS Code pattern for running a shell command and opening a URL. I have not tested it in this Codespace. If it does not open the browser, a fallback is `"action": "debugWithChrome"` or opening port 5500 from the **Ports** panel.
6. **Summary stats.** Should there be a row at the top with counts such as "3 on track, 1 blocked"? It is not in scope now. If added, the Coder writes the markup and the Designer writes the styles, under new contract classes.
