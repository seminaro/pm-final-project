# Hypothesis & Success Metrics (Module 3)


## Pre-work · Hypothesis check


- **Role:** An on-duty delivery driver responsible for completing and documenting multiple stops accurately and efficiently.
- **Goal:** Keep the route on track and know which stop to serve next when the plan changes or the app is interrupted.
- **Friction / moment of misery:** When route changes arrive late or remaining stops disappear after an app crash, drivers lose time confirming or reconstructing the plan before they can continue.
- **Current workaround (M2):** Drivers and dispatchers use WhatsApp, texts, calls, paper manifests, screenshots, and manual updates when route information in RouteLogic is late or unavailable.
- **Problem hook (M1):** RouteLogic’s complexity is slowing frontline work while its largest customer trials a simpler competitor, putting daily usage and renewals at risk.
- **Value proposition (M1):** Velocity simplifies frontline dispatch without removing enterprise capabilities. This pilot focuses on keeping drivers’ current assignments and remaining stops available in RouteLogic so they can continue their routes without relying on a backup process.


## Read your data snapshots


### Snapshot 1 · Feature Adoption by Role


The Live Dispatch Board is used by 88% of daily active drivers, making it a natural place to improve access to the current assignment and remaining stops. Low Shift Scheduling adoption among drivers (15%) and coordinators (42%) does not explain the late updates or lost stops reported in M2. Adoption tells us where to test the improvement, not how much time drivers currently lose.


### Snapshot 2 · Coordinator Daily Dispatch Workflow Completion


Coordinators take 8.2 minutes to assign routes versus a 4.0-minute benchmark. That shows friction before the driver handoff, but it does not measure how long drivers spend calling, messaging, or reconstructing a route. Compliance is the largest measured coordinator bottleneck, but it does not match the driver pain documented in M2.


### Snapshot 3 · Account Health & CSAT by Segment


Reported time lost to manual workarounds rose from about 9 to 31 minutes per day. This is the closest existing measure to the pilot KPI, but the snapshot does not isolate drivers or route-related workarounds. Driver Core Dispatch CSAT is 4.3/5, which provides a reference for the product guardrail. The 30-point Coordinator NPS decline and the fact that 4 of 5 accounts cited complexity as a churn reason reinforce the urgency without proving that this specific driver problem causes churn.


## Step 3 · Craft your hypothesis


- **Qualitative evidence (M2):** “I had to call the office to read them to me off a screen. Twenty minutes gone.” (Driver, UXR-03.) A dispatcher described relying on off-platform tools when route changes did not reach drivers in time: “We keep a WhatsApp group as the real system.” (Fleet dispatcher, UXR-02.)
- **Quantitative evidence (M3):** Average daily time lost to manual workarounds rose from about 9 to 31 minutes. This shows the scale and direction of the broader problem. The driver interview gives a concrete example of lost time, but neither source establishes an average for route-related workarounds among drivers.
- **Persona:** An on-duty delivery driver who needs to know which stop to serve next without calling dispatch or piecing together the route from messages, screenshots, or paper.
- **Problem you are solving:** Reduce the time drivers lose confirming route changes or recovering missing stops when RouteLogic does not reliably show the current plan.
- **Strategic outcome:** Drivers spend less time on manual workarounds and rely on RouteLogic more often to continue their routes without dispatch intervention. That makes RouteLogic more useful in daily operations and could support enterprise renewals; the pilot measures time saved, not churn.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:**
    - **Metric:** Average daily time lost to route-related manual workarounds, measured in minutes per driver-shift.
    - **Definition:** Add up the minutes drivers spend calling or messaging dispatch, checking paper manifests or screenshots, or reconstructing missing stops because a route update was late or route information was unavailable. Divide by the number of driver-shifts with a completed log, including shifts with zero workaround minutes.
    - **Current value / baseline:** M3 reports 31 minutes per day lost to manual workarounds, up from about 9 minutes. This is the broader reference point, not the driver-specific baseline. Measure the baseline for route-related workarounds during the two weeks before the pilot.
    - **Target:** Reduce average workaround time by at least 25% versus the measured driver baseline. For example, a baseline of 20 minutes per driver-shift gives a target of 15 minutes or less.
    - **Observation rule:** Use the same end-of-shift log and definition of a workaround before and during the pilot. Record zero when a driver reports no workaround; treat a missing log as missing, not zero. Report the log completion rate for both periods.
    - **Safety rule:** Drivers should log workaround time only when safely stopped or after the shift.
- **Guardrail metric (product signal):** Driver Core Dispatch CSAT must not decline from the pilot group’s pre-pilot score. The M3 reference is 4.3/5. Use the same survey question and scale before and during the pilot.
- **Decision window:** Collect a two-week driver baseline, then run a four-week pilot on comparable shifts. Cross-check a sample of logged calls and messages against dispatch records. Scale if average workaround time falls by at least 25% and the CSAT guardrail holds. Extend if too few shifts have usable logs or if log completion differs enough between periods to make the comparison unreliable. Pivot if the logs show that a different route-related failure accounts for most of the lost time. Stop this version if it shows no meaningful improvement or Core Dispatch satisfaction declines.
- **Full hypothesis:** If RouteLogic Velocity keeps current assignments and remaining stops reliably available to on-duty delivery drivers, they will spend less time calling dispatch, checking backup messages, or reconstructing their routes. During a four-week pilot, average daily time lost to route-related manual workarounds will fall by at least 25% versus the driver-specific pre-pilot baseline, without a decline in Driver Core Dispatch CSAT.