# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A three-year delivery driver who completes dozens of stops per shift, often outdoors and one-handed.
- **Primary metric:** Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number: Time lost to manual workarounds rose from about 9 to 31 minutes a day. Coordinator NPS fell from +18 to -12. Four of five accounts now cite complexity as a reason to leave, up from one of eight
- **Moment of misery:** Diego: "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01)
- **Guardrail:** Manager Reporting satisfaction stays at or above 4.0 (it is 4.5 now), so simplifying the frontline doesn't hurt the admin features customers bought.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 2 | 4 | Time Sinker | Later | It fixes a real 14.6-minute coordinator pain, but it doesn't touch Mark Delivered and needs heavy pre-fill logic. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | Drivers barely use reporting (3%), and the AI work does nothing for in-app delivery completion. |
| B3 Shift Handoff Wizard | 2 | 2 | Fill-In | Now | It's cheap and saves coordinators time, but Diego never sees it. |
| B4 Mobile-First Coordinator Dashboard | 2 | 5 | Time Sinker | Cut | It's a big rebuild for coordinators and doesn't fit a 4-person, 6-week window. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | It's easy but changes nothing for Diego or the metric. |
| B6 Driver Alert Notifications | 3 | 2 | Fill-In | Now | It's the only driver-facing item and fixes stale routes (BUG-2044), but it doesn't move Mark Delivered. |
| B7 Contextual AI ETA Display | 1 | 4 | Time Sinker | Cut | Only 11% of drivers use ETAs, and adding more to the screen goes against "strip the noise." |
| B8 Fleet Analytics Manager View | 1 | 5 | Time Sinker | Cut | It's a Sales ask that adds more back-office, and Reporting already scores 4.5 |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | It's cheap and useful for legal, but it does nothing for drivers. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Now | It helps onboarding (BUG-2090), but for coordinators, not Diego. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B3 Shift Handoff Wizard**, It's cheap and saves coordinators time, but Diego never sees it.
- **B6 Driver Alert Notifications**, It's the only driver-facing item and fixes stale routes (BUG-2044), but it doesn't move Mark Delivered.
- **B10 In-App Coordinator Training**, It helps onboarding (BUG-2090), but for coordinators, not Diego.

### NEXT, GA Release (weeks 5-8)
- _(none)_

### LATER, backlog
- **B1 One-Click Compliance Checklist**, It fixes a real 14.6-minute coordinator pain, but it doesn't touch Mark Delivered and needs heavy pre-fill logic.
- **B5 Step Progress Indicator**, It's easy but changes nothing for Diego or the metric.
- **B9 Compliance Audit Trail Export**, It's cheap and useful for legal, but it does nothing for drivers.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, Drivers barely use reporting (3%), and the AI work does nothing for in-app delivery completion.
- **B4 Mobile-First Coordinator Dashboard**, It's a big rebuild for coordinators and doesn't fit a 4-person, 6-week window.
- **B7 Contextual AI ETA Display**, Only 11% of drivers use ETAs, and adding more to the screen goes against "strip the noise."
- **B8 Fleet Analytics Manager View**, It's a Sales ask that adds more back-office, and Reporting already scores 4.5
