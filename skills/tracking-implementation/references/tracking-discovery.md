# Tracking Discovery

A focused variant of tracking discovery. Instead of mapping the entire codebase, discover only the tracking patterns relevant to the files and modules touched by the current diff.

## Goal

Find the **nearest tracking pattern** to each file that needs instrumentation, so generated code suggestions follow existing conventions.

## Discovery Steps

### 1. Identify the Modules Touched by the Diff

From the `git diff` output, extract the set of directories/packages containing changed files. These are the "target modules."

### 2. Search for Tracking Calls Within Target Modules

Search each target module for tracking call patterns. Use multiple keyword families to avoid missing alternate patterns:

**Action keywords**: `track(`, `logEvent(`, `capture(`, `record(`, `trackEvent(`, `.track(`

**Hook keywords**: `useTrack`, `useAnalytics`, `useLogEvent`, `useAmplitude`

**Import keywords**: `amplitude`, `analytics`, `segment`, `rudder`, `mparticle`, `telemetry`, `tracking`

If matches are found within the target modules, identify:

- File paths containing tracking calls
- The function/method/hook used to track
- How event names are specified (inline string, constant, enum)
- How properties are passed (inline object, typed interface, builder)

### 3. If No Tracking Found in Target Modules, Expand Search

Search one level up — the parent directory or sibling packages. If still no results, broaden to the whole repository using the same keywords.

Also check shared/common packages for centralized analytics wrappers:

- Look for files named `analytics.*`, `tracking.*`, `events.*`, `telemetry.*`
- Look for directories named `analytics/`, `tracking/`, `telemetry/`

### 4. Trace the Abstraction Chain

Once a tracking call is found, trace it briefly:

1. What function/hook is called at the call site?
2. What does that function import or wrap?
3. Does it reach an SDK directly or go through another layer?

Stop tracing after 2-3 levels. The goal is to understand the pattern, not map the full chain.

### 5. Identify Event Naming and Property Conventions

From the discovered tracking calls, extract:

- **Naming convention**: `Title Case`, `snake_case`, `camelCase`, `SCREAMING_CASE`, `dot.separated`
- **Name source**: inline strings, constants file, enum, generated definitions
- **Property style**: inline objects, typed interfaces, shared property sets
- **Common properties**: properties that appear across multiple events (these are likely expected on all events)

### 6. Record a Discovery Summary

Produce a brief summary (not a full tracking map) with:

```
## Tracking Patterns for [module/package name]

**Tracking function**: `trackEvent(name, properties)` from `@app/analytics`
**Event naming**: Title Case (e.g., "Button Clicked", "Page Viewed")
**Property style**: Inline objects with snake_case keys
**Common properties**: `page`, `source`, `project_id`
**Event name source**: Constants in `src/analytics/events.ts`
**Example call**:
  trackEvent('Feature Activated', { feature_name: 'dark_mode', source: 'settings' });
```

This summary is sufficient to generate code suggestions that match existing patterns.
