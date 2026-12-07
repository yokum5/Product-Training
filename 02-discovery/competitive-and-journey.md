# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** _(not filled in)_
- **Goal, what is this user ultimately trying to achieve?:** _(not filled in)_
- **Friction, the main barrier (moment of misery) stopping them:** _(not filled in)_
- **External tools the user is forced to use:** _(not filled in)_
- **The process, the 3–5 manual steps they take:** _(not filled in)_
- **Core frustration, where the process feels most "broken":** _(not filled in)_
- **The evidence, a quote or behavior from the research:** _(not filled in)_
- **Journey map, a shareable link or the map file you committed:** _(not filled in)_

------------------------------------------------------------------------------------------------------------------------------

# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Persona 1: Delivery Driver (Primary Frontline User)
- **Goal, what is this user ultimately trying to achieve?:** Complete deliveries quickly and reliably without administrative overhead slowing down route execution.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** When trying to complete a routine delivery, the driver must navigate multiple screens to perform a simple action, deal with crashes, poor connectivity, or failed uploads, and cannot trust the app to work when needed. As a result, they fall back to texting dispatchers, taking screenshots, or carrying paper manifests
- **External tools, the outside platforms or tools the user is forced to use:** SMS/Text messaging, WhatsApp, paper manifests, and phone calls to dispatch are used as backups or substitutes when Velocity is too slow, crashes, loses routes, or fails to sync updates.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Screenshot the route before departure in case the stop list disappears.
2. Complete deliveries using the screenshot or paper manifest as the working route plan.
3. When a delivery is completed, text or call dispatch instead of navigating Velocity's multi-screen completion flow.
4. Retake proof-of-delivery photos when upload status is unclear.
5. Reconcile delivery status later in Velocity once connectivity or app stability returns.
- **Core frustration, the exact moment the process feels most “broken”:** The process feels most broken when a simple, high-frequency action such as "Mark Delivered" requires multiple screens and cannot be trusted to complete reliably. At that point, using Velocity is slower than sending a text message, so the driver abandons the product during the moment it should be most useful.
- **The evidence, a specific quote or behavior from the research that proves this:** Quote: "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01)

Supporting behaviors: "I screenshot my route every morning as a backup." (UXR-06); "Five of seven drivers keep a paper manifest 'just in case the app dies.'" (UXR-12).

Supporting bugs: BUG-2055 (Mark Delivered requires 3 taps across 3 screens), BUG-2031 (route lost after crash), BUG-2050 (offline stop list fails to load), BUG-2061 (proof-of-delivery uploads fail silently).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** Future State Journey: Velocity Restores Speed for Delivery Drivers
Plain Text
TODAY
Screenshots → Paper Manifests → Text Dispatch → Reconcile Later
 
↓ VELOCITY INITIATIVE ↓
 
FUTURE
Trusted Route → Fast Delivery → Reliable Sync → Finish Route
1. Start Confidently

User Action
 → Open route and start work immediately → No screenshots or paper backups required

Internal State
 → "I trust today's route will be available when I need it."

Pain Point Addressed
 → Crashes, lost routes, and offline failures force backup workflows

2. Complete Deliveries Instantly

User Action
 → Mark stop delivered in one action → Return focus to customers

Internal State
 → "The app helps me move faster, not slower."

Pain Point Addressed
 → Three-screen completion flow creates unnecessary administrative effort

3. Stay Connected Automatically

User Action
 → Route changes sync instantly → Continue driving with confidence

Internal State
 → "I know I'm working from current information."

Pain Point Addressed
 → Delayed updates and failed synchronization drive texting and calls

4. Finish Without Rework

User Action
 → Proof of delivery saves automatically → End route with nothing to reconcile

Internal State
 → "My work is finished when the delivery is finished."

Pain Point Addressed
 → Failed uploads, uncertainty, and manual follow-up create duplicate work

One-Page Timeline
Stage	User Action → Benefit	Internal State	Pain Point Addressed
1. Start Confidently	Open route instantly → Begin work without backups	Trusts route availability	Lost routes, offline failures
2. Complete Deliveries Instantly	One-tap completion → Finish stops faster	Feels productive, not administrative	Multi-screen delivery workflow
3. Stay Connected Automatically	Receive live updates → Avoid wrong turns and delays	Trusts operational data	Sync lag and stale information
4. Finish Without Rework	Auto-save proof of delivery → No reconciliation later	Confidence work is complete	Upload failures and duplicate effort
Competitive Advantages Over the Manual Workaround
1. One Trusted Source of Truth

Velocity becomes the operational system itself, eliminating screenshots, paper manifests, texts, and duplicate records.

2. Faster Than Human Coordination

Real-time route updates and delivery confirmation outperform phone calls, WhatsApp messages, and dispatcher intervention.

3. No End-of-Day Reconciliation

Drivers complete work once, in the moment, instead of reconstructing deliveries later from memory, notes, or messages.
