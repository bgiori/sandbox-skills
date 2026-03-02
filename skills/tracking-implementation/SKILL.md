---
name: tracking-implementation
description: >
  Analyze a git branch diff, determine if new event tracking is needed, and implement
  the instrumentation directly in the source code. Discovers existing tracking patterns,
  designs events with properties, inserts tracking calls, and validates the build.
  Use when a branch needs tracking added, when the user asks "add tracking for this
  change", "instrument events for this branch", or "implement event tracking for this PR".
---

# Tracking Implementation

Analyze a branch diff against its base to determine whether new event instrumentation is needed, and if so, produce a structured tracking plan with ready-to-use code suggestions.

## Workflow

1. **Assess** — Diff the branch, determine if changes require new event instrumentation
2. **Discover** — Find existing tracking patterns near the changed code
3. **Plan** — Design events, properties, and placement
4. **Implement** — Add tracking code to source files, validate build

## Step 1: Assess the Diff

Run `git diff origin/HEAD...HEAD` to get the branch changes.

Parse the diff to understand:

- What files changed and in which modules/packages
- What the behavioral change is (new UI, new API, new flow, refactor, bug fix, etc.)
- Whether the change is user-facing or purely internal

Read [references/instrumentation-criteria.md](references/instrumentation-criteria.md) and evaluate the diff against the criteria.

**Important**: Only evaluate the code additions against the instrumentation criteria. Existing code not touched by the diff must not be considered for instrumentation.

**If no instrumentation is needed**: Report the assessment and halt.

## Step 2: Discover Existing Tracking Patterns

Before suggesting events, understand how the codebase already tracks events so suggestions are consistent.

Read [references/tracking-discovery.md](references/tracking-discovery.md) and follow the discovery process scoped to the modules touched by the diff. The goal is to find:

- The tracking function/hook/method used in this area of the code
- Event naming convention (casing, structure)
- Property naming convention
- How event names are defined (inline strings, constants, enums)
- Common/shared properties

**If no tracking patterns are found anywhere in the codebase**: Report the assessment and halt. Be very sure there's no tracking whatsoever. Otherwise find a simple inline tracking solution to implement.

## Step 3: Design the Tracking Plan

For each event to track, read [references/good-events.md](references/good-events.md) and design:

- **Event name** — following the discovered naming convention
- **Properties** — following the discovered property style, including context properties
- **Trigger** — what user or system action causes this event
- **Location** — the specific file and code location where the event should be tracked
- **Category** — interaction, lifecycle, system, or outcome

### Placement Heuristics

- Track **at the point of intent**, not deep in implementation. Prefer tracking in UI handlers, route handlers, or controller methods rather than in utility functions or data layers.
- Track **after validation succeeds** (e.g., after form validation passes, not on every submit attempt).
- For **page/screen views**, track in the component mount or route handler.
- For **async operations**, track the initiation and the outcome separately (e.g., `Export Started` and `Export Completed`).
- Avoid tracking inside loops, frequently-called renders, or hot paths.

## Step 4: Implement and Validate

For each event in the Step 3 tracking plan, apply the changes to the source files.

### 4a. Add Tracking Code

For each planned event:

1. **Add imports** — Import the tracking function, hook, or module discovered in Step 2 if not already imported. Follow the existing import style (named vs default, path aliases, grouping).
2. **Add event name definitions** — If the codebase uses constants, enums, or a centralized event registry, add the new event name there first. If inline strings are the convention, skip this. DO NOT edit generated files. Some codebases use code generated SDKs based on remote plans. Prefer inline editing unless the codebases uses manual co-located contsants.
3. **Insert the tracking call** — Place the call at the location identified in the plan. Include the event name and all planned properties.

### 4b. Validate the Build

Run the project's build, typecheck, or compile command to verify no errors were introduced. Discover the correct command by inspecting the project's build configuration:

- Check the nearest dependency manifest (`package.json`, `Makefile`, `build.gradle`, `Cargo.toml`, `pyproject.toml`, etc.) for build/check/typecheck scripts
- For monorepos, scope the build to the affected package if possible

If the build fails, fix the errors and re-run until it succeeds.
