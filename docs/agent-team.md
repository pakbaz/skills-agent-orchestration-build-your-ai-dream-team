# Agent team

I use GitHub Copilot CLI in a Codespace to orchestrate the work on Mona's Project Pulse dashboard.

## Orchestrator

- **Name:** Orchestrator
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer. It turns the plan into phases and delegates work with clear file scopes.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Name:** Planner
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements. It produces an ordered implementation plan with file assignments, dependencies, risks, and validation expectations.
- **Definition:** `.github/agents/planner.agent.md`

## Designer

- **Name:** Designer
- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the dashboard UI and UX. It provides the visual hierarchy, responsive layout, accessibility, interaction flow, status badges, project cards, and deterministic CSS hooks.
- **Definition:** `.github/agents/designer.agent.md`

## Coder

- **Name:** Coder
- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the application and support configuration. It writes clear, testable code and can configure `.vscode/launch.json` for the dashboard preview.
- **Definition:** `.github/agents/coder.agent.md`
