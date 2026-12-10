# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors

- **Persona:** An on-duty delivery driver who needs to know which stop to serve next when dispatch changes the route or the app is interrupted.
- **Primary metric:** Reduce average time lost to route-related manual workarounds by at least 25% per driver-shift in a four-week pilot versus a two-week driver baseline. Use the same end-of-shift log in both periods, include reported zero-workaround shifts, and track missing logs separately. The M3 figure of 31 minutes/day is a broader reference, not a driver baseline.
- **Moment of misery:** Late reassignments and missing stops after a crash force drivers to check WhatsApp, call dispatch, or reconstruct the route. “I had to call the office to read them to me off a screen. Twenty minutes gone.” (Driver, UXR-03.)
- **Guardrail:** Driver Core Dispatch CSAT must not decline from the pilot group’s pre-pilot score. M3 reference: 4.3/5. Use the same survey question and scale before and during the pilot.

## Scoring

| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---:|---:|---|---|---|
| B1 One-Click Compliance Checklist | 1 | 3 | Time Sinker | Cut | The 14.6-minute compliance step is a coordinator bottleneck; shortening it doesn’t help drivers get route updates or recover missing stops. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | Report automation consumes pilot capacity without reducing calls, messages, or route reconstruction for drivers. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Cut | A cleaner shift handoff could prevent some confusion, but the stated time saving is not evidence that drivers get mid-shift changes sooner. |
| B4 Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Cut | Faster coordinator access might help upstream, but a broad redesign doesn’t ensure the updated route reaches the driver or remains available after a crash. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | Cheap to build, but showing coordinators where they are in a workflow doesn’t tell drivers which stop to serve next. |
| B6 Driver Alert Notifications | 5 | 2 | Quick Win | Now | A route-change alert that opens the updated assignment in the Live Dispatch Board directly targets the WhatsApp and call workaround; defer compliance flags. |
| B7 Contextual AI ETA Display | 1 | 2 | Fill-In | Later | An inline ETA may make a prediction easier to find, but it won’t tell a driver that the assignment changed or restore missing stops. |
| B8 Fleet Analytics Manager View | 1 | 5 | Time Sinker | Cut | Executive drill-down may serve managers, but it won’t help a driver recover the current route mid-shift. |
| B9 Compliance Audit Trail Export | 1 | 3 | Time Sinker | Cut | Audit export serves a separate enterprise need and doesn’t reduce the route-related workaround minutes the pilot measures. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later | Training may reduce some coordinator errors, but it won’t fix a delayed update or an app that loses the remaining stops. |

## Roadmap

### NOW · Pilot (4 weeks, 3 accounts)

- **B6 Driver Alert Notifications:** A route-change alert that opens the updated assignment in the Live Dispatch Board directly targets the WhatsApp and call workaround; defer compliance flags.

### NEXT · GA Release (weeks 5–8)

- None committed; use pilot results to determine GA scope.

### LATER · Backlog

- **B5 Step Progress Indicator:** Cheap to build, but showing coordinators where they are in a workflow doesn’t tell drivers which stop to serve next.
- **B7 Contextual AI ETA Display:** An inline ETA may make a prediction easier to find, but it won’t tell a driver that the assignment changed or restore missing stops.
- **B10 In-App Coordinator Training:** Training may reduce some coordinator errors, but it won’t fix a delayed update or an app that loses the remaining stops.

### ✂ Cut List

- **B1 One-Click Compliance Checklist:** The 14.6-minute compliance step is a coordinator bottleneck; shortening it doesn’t help drivers get route updates or recover missing stops.
- **B2 Smart Daily Report Auto-Fill:** Report automation consumes pilot capacity without reducing calls, messages, or route reconstruction for drivers.
- **B3 Shift Handoff Wizard:** A cleaner shift handoff could prevent some confusion, but the stated time saving is not evidence that drivers get mid-shift changes sooner.
- **B4 Mobile-First Coordinator Dashboard:** Faster coordinator access might help upstream, but a broad redesign doesn’t ensure the updated route reaches the driver or remains available after a crash.
- **B8 Fleet Analytics Manager View:** Executive drill-down may serve managers, but it won’t help a driver recover the current route mid-shift.
- **B9 Compliance Audit Trail Export:** Audit export serves a separate enterprise need and doesn’t reduce the route-related workaround minutes the pilot measures.

## Interactive Roadmap

- **Prototype/roadmap screenshot link (paste into your deliverables):** [RouteLogic Velocity interactive roadmap](velocity-roadmap.html)
