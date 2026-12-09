# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A three-year delivery driver who completes dozens of stops per shift, often outdoors and one-handed.
- **Goal, what is this user ultimately trying to achieve?:** Mark each stop delivered and move to the next one quickly, without touching anything he doesn't need.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** At a rainy doorstep with a package in one hand, he must tap through three screens to mark a stop delivered, so he has started texting his dispatcher instead. The app has become something he works around rather than works in.
- **External tools, the outside platforms or tools the user is forced to use:** Phone text messaging (to the dispatcher), a paper manifest as a backup (supported by UXR-12, where 5 of 7 drivers keep one), and repeated photo retakes inside the app (supported by UXR-07 and BUG-2061). Only the texting is documented for Diego himself (UXR-01); the others come from other drivers in the same research.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Reaches the doorstep, hands over or sets down the package, and needs to log the delivery.
2. Sees that the app requires three taps across three screens and decides that is unworkable in the rain with one hand full.
3. Opens his phone's messaging app and texts the dispatcher that the stop is done.
4. Moves on to the next stop, often without opening RouteLogic.
5. The dispatcher reads the text and either re-enters it or leaves it outside the system (the research doesn't say which).
- **Core frustration, the exact moment the process feels most “broken”:** At a rainy doorstep with a package in one hand, having to tap through three screens just to mark a single stop delivered.
- **The evidence, a specific quote or behavior from the research that proves this:** UXR-01 (Diego): "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." Corroborated by BUG-2055: "Mark delivered" requires 3 taps across 3 screens, with no single-tap completion, and is the top frontline complaint driving off-platform workarounds.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** competitive-and-journey-onepage.md
