# What Makes a Good Event

Use this reference when designing events for a tracking plan.

## Create Analytical Value

A good event provides context for analyzing user behavior within an application. Precision tracked events identify what happened, where, and with what context. Our goal when tracking events is to transcend page views and other vanity metrics and focus on real analytical value.

When deciding to track an event, take an analysis and outcome oriented approach, reflect on:

- What value does this event add when analyzing my user's behavior?
- How does this event interact with other events tracked around it to paint a complete picture of user behavior?

## Event Philosophy

### Business Outcomes, Not UI Interactions

Track **what happened**, not what was clicked. Events should describe meaningful state changes, business actions, and behavioral transitions.

- ✅ `Order Completed`, `Video Watched`, `Trial Started`, `Search Performed`
- ❌ `Button Clicked`, `Modal Opened`, `Link Clicked`, `Dropdown Selected`

### Autocapture-First Philosophy

Do NOT create custom "Page Viewed" or navigation-tracking events — Amplitude Autocapture handles these automatically. Focus custom instrumentation on:

- **State changes** — something in the system changed (`Subscription Upgraded`, `Item Added to Cart`)
- **Business actions** — the user accomplished something (`Report Exported`, `Cohort Created`)
- **Behavioral transitions** — the user moved through a meaningful flow (`Onboarding Completed`, `Trial Started`)

## Event Naming

### Structure

Use a consistent `Object Action` or `Action Object` pattern. Pick one and stay consistent with the existing codebase conventions.

| Pattern        | Example                                                | Common In           |
| -------------- | ------------------------------------------------------ | ------------------- |
| Object Action  | `Order Completed`, `Trial Started`, `Search Performed` | Amplitude, Mixpanel |
| Action Object  | `Complete Order`, `Start Trial`, `Perform Search`      | Segment             |
| Noun Verb Past | `order_completed`, `trial_started`, `search_performed` | Backend systems     |

### Naming Rules

- Match the naming convention already used in the codebase (discover it first)
- Use past tense for completed actions (`Completed`, `Started`, `Created`)
- Be specific enough to distinguish context (`Report Exported` not `Exported`)
- Name events after outcomes, not UI elements (`Search Performed` not `Search Button Clicked`)
- Avoid implementation details in names (`Feature Enabled` not `Redux State Updated`)

## Event Properties

### Limits

Each event should have a **maximum of 7 properties**. If you need more, reconsider whether the event is too broad or whether some properties belong as user/group properties instead.

### Core Principles

Properties must be **factual, stable, and durable**:

- **Factual** — describes objective state, not inferred intent (`plan: "business"`, not `is_power_user: true`)
- **Stable** — the value doesn't change retroactively (`order_id`, not a derived metric)
- **Durable** — the property remains meaningful as the product evolves

### Required Context Properties

Every event should carry enough context to answer "who did what, where, and in what context":

| Property          | Purpose                       | Example                                    |
| ----------------- | ----------------------------- | ------------------------------------------ |
| Location / source | Where in the app              | `page: "settings"`, `section: "billing"`   |
| Entity / object   | What was acted upon           | `plan: "business"`, `cohort_id: "abc-123"` |
| Content / value   | What was the value or outcome | `query: "revenue"`, `result_count: 42`     |

### Linkability Across Funnel Events

Properties must be **linkable** — use identical property names for the same concept across related events so they can be connected in funnel and path analyses.

- ✅ Use `product_id` on both `Product Viewed` and `Product Added to Cart`
- ❌ Use `product_id` on one and `item_id` or `sku` on the other

### Property Design Principles

- **Use enums over free text** when the set of values is bounded (e.g., `source: "sidebar" | "header" | "search"`)
- **Include IDs for entities** when the event relates to a specific object (e.g., `project_id`, `dashboard_id`)
- **Include counts and indices** for list/position context (e.g., `result_index: 3`, `item_count: 12`)
- **No PII** — never include emails, names, phone numbers, or IPs unless explicitly required and approved

### Property Naming

- Match the existing property naming convention (Title Case, lower case, snake_case, camelCase, etc.)
- Use consistent names across events (`project_id` everywhere, not `projectId` in some and `project_id` in others)
- Prefix with context when ambiguous (`source_page` vs `destination_page`)

## Event Granularity

### Too Granular (Avoid)

```
Save Settings Completed
Cancel Settings Completed
Delete Project Completed
Archive Project Completed
```

### Right Granularity

```
Settings Updated { action: "save" | "reset", page: "billing" }
Project Action Completed { action: "delete" | "archive", project_id: "abc-123" }
```

### Too Broad (Avoid)

```
Action Performed { type: "update", target: "settings", name: "save", page: "billing" }
```

## Event Categories

Structure tracking around these event types. Prefer **Lifecycle** and **Outcome** events over interaction-level tracking.

| Category      | Purpose                    | Examples                                      |
| ------------- | -------------------------- | --------------------------------------------- |
| **Lifecycle** | Feature or flow milestones | `Onboarding Completed`, `Trial Started`       |
| **Outcome**   | Success/failure of a goal  | `Export Completed`, `Search Returned Results` |
| **State**     | Meaningful state changes   | `Subscription Upgraded`, `Item Added to Cart` |
| **System**    | App-initiated events       | `Error Displayed`, `Notification Shown`       |

> **Note:** Page views and basic interactions (clicks, taps) should be handled by Autocapture. Reserve custom instrumentation for events that Autocapture cannot capture.

## Tracking Plan Entry Template

For each event, document:

```
Event: [Event Name]
Description: [1-sentence purpose — what question does this answer?]
Trigger: [What causes this event to fire]
Properties:
  - property_name (type) — description
  - property_name (type) — description
Category: lifecycle | outcome | state | system
```
