# RouteLogic Velocity — Delivery-Driver Journey Map

> **Persona:** A delivery driver completing a multi-stop route under time pressure, often outdoors and with unreliable connectivity. The dispatcher is included where route changes or status visibility affect the driver's work.
>
> The chart maps the **current experience** from route preparation through dispatch handoff. Ratings summarize reported experience directionally (1 = very difficult, 5 = very easy); they are not measured survey scores.

```mermaid
journey
    title Current Delivery-Driver Journey — RouteLogic
    section Prepare for the route
      Find today's route among feature-heavy menus: 2: Driver
      Start route and check first stops: 2: Driver
      Keep paper or screenshots as backup: 2: Driver
    section Load and follow the route
      Load the stop list before leaving coverage: 2: Driver
      Navigate using route and GPS: 2: Driver
      Work around closures or loading-dock access: 2: Driver
      Confirm arrival despite GPS drift: 2: Driver
    section Respond to disruption
      Receive dispatch reassignment after 8–15 minutes: 1: Driver, Dispatcher
      Continue on stale route or check WhatsApp: 1: Driver, Dispatcher
      Keep working when offline stop list is blank: 1: Driver
    section Complete a stop
      Mark delivery through three screens: 1: Driver
      Upload proof with no clear success signal: 1: Driver
      Find the flow to report a failed delivery: 2: Driver
    section Recover and hand off
      Reopen app after crash and find remaining stops lost: 1: Driver
      Call office or message dispatch to reconstruct route: 1: Driver, Dispatcher
      Wait for completed status to appear on dispatch board: 2: Driver, Dispatcher
      Continue to the next stop: 3: Driver
```

## What the journey reveals

- **Core work is hard to reach:** route start and delivery completion are buried or take too many steps. Drivers compensate with paper manifests and messages (UXR-01, UXR-11, UXR-12; BUG-2055, BUG-2079).
- **Disruptions break route continuity:** reassignments arrive late, offline routes may not load, and crashes can lose remaining stops (UXR-02, UXR-03, UXR-06; BUG-2031, BUG-2044, BUG-2050).
- **Completion and coordination are hard to trust:** uploads can fail silently and dispatch status can lag, while route guidance may miss local access conditions (UXR-05, UXR-07, UXR-09; BUG-2061, BUG-2068, BUG-2072).

**Velocity opportunity:** make the active route easy to start, preserve it through outages or restarts, make route changes visible, and confirm stop completion and sync clearly. Keep advanced enterprise capabilities available without letting them obstruct the driver's daily path.

*Evidence: RouteLogic UXR notes and bug reports in `02-discovery/RouteLogic - UXR Notes & Bugs.md`. The proposed opportunities are targets to validate, not claims about shipped functionality.*
