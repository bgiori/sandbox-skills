# Instrumentation Criteria

Use this reference to decide whether a code change warrants new event tracking.

## Changes That Typically Require Instrumentation

### User-Facing Interactions (High Signal)

- New pages, views, or screens
- New forms, wizards, or multi-step flows
- New buttons, CTAs, or interactive elements that drive key actions
- New modals, dialogs, or confirmation prompts
- New search, filter, or sort interactions
- New toggles, settings, or preference changes
- New file upload/download/export actions
- New sharing, collaboration, or invite flows

### Feature Lifecycle Events (High Signal)

- Feature activation, onboarding, or first-use moments
- Feature configuration or setup completion
- Upgrade, downgrade, or plan change flows
- Paywall or gating interactions
- Error states the user encounters and how they recover

### Integration and Data Flow (Medium Signal)

- New third-party integration setup or connection
- New webhook, API key, or credential management
- New data import/export operations
- New sync or refresh actions

### Navigation and Discovery (Medium Signal)

- New navigation paths or entry points to features
- New deep-link or routing destinations
- New tab, panel, or section reveals
- New contextual help, tooltip, or onboarding step interactions

## Changes That Typically Do NOT Require Instrumentation

- Pure refactors with no behavioral change
- Bug fixes that restore existing behavior (unless the bug itself was untracked)
- Dependency or library updates
- Build, CI/CD, or infrastructure changes
- Test additions or modifications
- Code style, formatting, or linting changes
- Internal logging or observability changes (unless user-facing)
- Documentation updates
- Type-only changes (interfaces, type definitions)
- CSS/styling changes with no interaction change

## Gray Areas — Use Judgment

- **Performance improvements**: Track if the improvement is user-perceptible (e.g., load time of a key view).
- **Backend-only changes**: Track if they change what the user sees or can do (e.g., new API endpoint that powers a new feature).
- **Error handling changes**: Track if they introduce new user-visible error states or recovery flows.
- **Accessibility improvements**: Generally don't track unless they introduce new interaction patterns.

## Decision Heuristic

Ask: "If a product manager wanted to measure the success of this change, what question would they ask?"

- If the answer is measurable via an event → instrumentation needed
- If the answer is "nothing changed from the user's perspective" → no instrumentation
- If unsure → err on the side of tracking (a skipped event is invisible, an unused event is cheap)
