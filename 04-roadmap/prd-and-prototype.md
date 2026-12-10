# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B10 In-App Coordinator Training : 	It helps onboarding (BUG-2090), but for coordinators, not Diego.
- **My finalized Must-Haves (after overriding the AI):** One tap on the current-stop screen, with no extra screens.
Big, thumb-reachable button for one-handed use in the rain.
Instant confirmation, so the stop completes and the next one loads.
Photo is optional, so the tap never waits on an upload.
Status syncs to the dispatcher board, including after a weak-signal gap.
- **What I demoted from Must → Should/Won’t, and why:** Demoted from Must to Should

Works without signal (offline status queue): It's the most likely item to overrun a two-week sprint for four people. The core fix is cutting three taps to one, and this works for drivers with normal signal. The risk is that rural drivers like Priya may still text.

Merged, not demoted

Big thumb-reachable target and instant confirmation: They stay Must, but they're part of the one-tap build, not separate tickets.

Explicit Won't (now)

Full offline mode and stop list caching (BUG-2050): It's a separate, larger fix, and only the status queue was ever in scope.
Home screen redesign and hiding features: This is the bigger bet, but it won't fit this sprint.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** My PRD makes explicit that the photo can never block completion. A vague brief like "make Mark Delivered faster" would likely have kept the proof photo as a required step, and Diego would still be stuck at the doorstep. By writing it as a rule (FR4: a stop completes with 0 photos) and logging the trade-off in the Decision Log, the one-tap promise stays true even on weak signal.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** No
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/prtal1/product_training/blob/main/04-roadmap/One-Tap%20Mark%20Delivered_%20prototype%20(2).html
