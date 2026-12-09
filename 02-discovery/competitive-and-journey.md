# RouteLogic Velocity: the driver's future-state route

**Persona:** Diego, a three-year delivery driver who completes dozens of stops a shift, often outdoors and one-handed.
**Goal:** Mark each stop delivered and move on, without touching anything he doesn't need.
**Friction today:** At a rainy doorstep with a package in one hand, he taps through three screens to mark a stop delivered, so he texts his dispatcher instead.

**Strategy:** Reclaim operational simplicity by stripping legacy noise, so RouteLogic is the fastest tool for everyday work.
**Why now:** Frontline usage is falling and the largest customer is trialing a simpler competitor.

---

## Timeline

**1. Arrive and open** → **2. Deliver** → **3. Confirm** → **4. Move on**

---

## The four stages

### 1. Arrive and open

- **User action:** Opens app → sees next stop and Start Route immediately.
- **Internal state:** Calm → app feels ready, not cluttered.
- **Pain point addressed:** Core actions buried 2–3 levels deep (BUG-2079).

### 2. Deliver

- **User action:** Taps once → stop marked delivered, one-handed.
- **Internal state:** Confident → no need to stop and look.
- **Pain point addressed:** Three taps across three screens to mark delivered (BUG-2055).

### 3. Confirm

- **User action:** Snaps proof photo → upload queues and retries automatically.
- **Internal state:** Reassured → clear "sent" status ends retakes.
- **Pain point addressed:** Silent photo failures, about 35% on weak signal (BUG-2061).

### 4. Move on

- **User action:** Glances at next stop → dispatcher board updates instantly.
- **Internal state:** Trusting → no text to the dispatcher needed.
- **Pain point addressed:** Status lag and stale routes after reassignment (BUG-2044, BUG-2072).

---

## Three advantages over texting the dispatcher

1. **Speed:** One tap → faster than writing a text at the doorstep.
2. **Single source of truth:** Status logs in-system → dispatcher stops re-entering texts and the board stays trusted.
3. **Complete record:** Photo, timestamp and stop ID captured together → an audit trail texts and paper can't offer.

---

*Stages 3 and 4 draw on research beyond Diego's own quote (UXR-07, UXR-09, BUG-2044, BUG-2061, BUG-2072). Evidence base: user interviews UXR-01 to UXR-12 and bug reports BUG-2031 to BUG-2090.*
