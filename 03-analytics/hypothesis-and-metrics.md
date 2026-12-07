# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | | _____ | _____ |
| _Leading indicator_ | | _____ | _____ |
| _Guardrail_ | | _____ | _____ |


-------------------------------------------------

# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Delivery Driver (Primary Frontline User)
- **Goal , what this user is ultimately trying to achieve:** Complete deliveries quickly and reliably without administrative overhead slowing down route execution.
- **Friction / moment of misery , the specific pain blocking their goal:** hen trying to complete a routine delivery, the driver must navigate multiple screens to perform a simple action, deal with crashes, poor connectivity, or failed uploads, and cannot trust the app to work when needed. As a result, they fall back to texting dispatchers, taking screenshots, or carrying paper manifests
- **Current workaround , the external tool or manual process they rely on (M2):** SMS/Text messaging, WhatsApp, paper manifests, and phone calls to dispatch are used as backups or substitutes when Velocity is too slow, crashes, loses routes, or fails to sync updates
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Velocity is losing enterprise customers because frontline coordinators are bypassing the platform with spreadsheets, chat tools, and simpler competitors whenever speed matters most, turning its greatest strength into its biggest liability
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Velocity transforms RouteLogic from a system coordinators have to manage into a system that helps them make decisions instantly, reducing operational effort while preserving enterprise-grade capability.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes. The adoption data strongly validates the Delivery Driver persona and strengthens the case that Velocity has accumulated capabilities that frontline users neither need nor use.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Yes. The workflow data strongly validates the workaround behavior and helps explain why users abandon Velocity even before completing the workflow.

What is interesting is that the data points to two different but related personas:

Delivery Drivers abandoning delivery actions because core tasks are slow and unreliable.
Coordinators abandoning workflow stages because administrative tasks become disproportionately expensive.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** The Driver × Scheduling (1.9) and Driver × Compliance (2.8) scores reveal that Velocity's frontline experience has become weighed down by administrative complexity, even while managers remain satisfied with reporting and control functions. Combined with the NPS collapse from +18 to -12 and a 3.4× increase in workaround time, the data confirms the problem hook: frontline users are increasingly abandoning Velocity to complete their work, creating the exact conditions that allow simpler competitors to position speed as their primary advantage

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01). Supporting evidence: "I screenshot my route every morning as a backup." (UXR-06) and "Five of seven drivers keep a paper manifest 'just in case the app dies.'" (UXR-12).
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Drivers are only satisfied with Core Dispatch (4.3) while Compliance scores 2.8 and Scheduling scores 1.9 (critical). Coordinator NPS has collapsed from +18 to -12, average workaround time increased from ~9 minutes to 31 minutes daily, and 4 of 5 churning accounts now cite complexity as a reason for leaving. Compliance workflow completion drops from 71% after route assignment to 48%, and compliance tasks take 14.6 minutes versus a 3-minute benchmark (4.9× slower).
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Delivery Driver (Primary Frontline User). Goal: Complete deliveries quickly and reliably without administrative overhead slowing down route execution. Confirmed friction: Drivers cannot trust Velocity to support core delivery actions because simple tasks require multiple screens, uploads fail, routes disappear offline, and crashes interrupt work, forcing them to rely on texting dispatchers, screenshots, and paper manifests.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Velocity makes routine delivery completion slower than the manual alternatives, causing drivers to abandon the platform during critical frontline workflows.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers complete delivery workflows inside Velocity instead of using texts, screenshots, paper manifests, or phone calls. Increased frontline adoption improves data quality, reduces workaround time, strengthens renewal confidence, and reduces churn driven by perceived product complexity.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Increase completion of core delivery actions inside Velocity (e.g., Mark Delivered completion rate and Proof-of-Delivery completion rate) by 25%+ while reducing delivery workflow time by at least 50%.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Core Dispatch CSAT must remain ≥4.3 and Live Dispatch Board adoption must remain above 85%. We must simplify workflows without degrading the capabilities frontline users already value.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 90-day pilot with at least 3 enterprise accounts. Proceed to scale only if: (1) workaround time drops by 20%+, (2) delivery workflow completion improves by 25%+, and (3) frontline CSAT for Compliance rises from 2.8 to at least 3.5. Pivot or stop if improvements remain below these thresholds.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on qualitative evidence that drivers are bypassing Velocity because routine delivery completion requires multiple screens, unreliable uploads, and backup processes ("I've started just texting my dispatcher instead"), and quantitative evidence showing Driver Compliance CSAT at 2.8, Driver Scheduling CSAT at 1.9, 31 minutes of daily workaround time, and a Coordinator NPS decline from +18 to -12, I believe that removing friction from core delivery workflows for the Delivery Driver persona will result in drivers completing delivery tasks inside Velocity rather than through texts, paper manifests, and screenshots, as measured by a 25% increase in in-product delivery workflow completion.

I expect this behavior change to improve frontline adoption, reduce complexity-driven churn risk, and strengthen retention by restoring Velocity as the fastest way to perform daily work. I will protect Core Dispatch satisfaction (CSAT ≥ 4.3 and Dispatch Board adoption ≥ 85%) and will make a go/no-go decision after a 90-day pilot with at least three enterprise accounts.
