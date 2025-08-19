# TrainSmart

An iOS app that personalizes your workout plan and guides you through UBC Rec North with live machine demand and indoor wayfinding—so you train smarter, walk less, and never wait in long lines.

## Problem

* New and visiting students feel overwhelmed in a large, multi-floor gym.
* People waste time hunting for machines and waiting in queues.
* Static, one-size-fits-all plans don’t adapt to what’s actually available right now.

## Who it’s for

* UBC students (especially newcomers) working out at the new 4-storey facility.
* Secondary: gym staff who want easier issue reports for broken equipment.

## Core value

* **Personalized plan** that fits your body, goals, and constraints.
* **Live, venue-aware guidance** that routes you to available equipment (or alternatives) and shows you exactly where to go in the building.

---

## Key features

### 1) Onboarding & profile

* Collect: age, height, weight, sex, goals, experience level, injuries/health conditions, equipment preferences/avoidances.
* Privacy-first: transparent data use, easy opt-out.

### 2) Weekly training blueprint

* Visual **human body diagram** showing target muscles across the week.
* Auto-balances push/pull/legs/conditioning with progressive overload.

### 3) Daily AI routine

* Uses OpenAI API to generate a **tailored plan for today**: exercise selection, sets/reps, rest times, substitutions if needed.
* Honors avoidances (e.g., “skip barbell squats-use hack squat or leg press”).

### 4) Indoor map & wayfinding (4 floors)

* Floor-aware map of the facility: where each machine is located.
* Turn-by-turn navigation between zones/floors to reduce wandering.

### 5) Live machine demand

* Lightweight, privacy-preserving signals of **what equipment is “hot” right now** (e.g., “clicked in last 20 min” or similar proxy).
* Crowd indicators by machine/zone so you can decide before you walk.

### 6) Dynamic rerouting

* If your next machine is busy, the app proposes **equivalent alternatives** that work the same muscles with similar stimulus.

### 7) Equipment issues & preferences

* One-tap **report out-of-service** (optionally with photo).
* Persistent **“avoid list”** (injury-friendly training) with intelligent swaps.

---

## How it works (high level)

**Client (iOS, Swift)**

* SwiftUI app with HealthKit for heart rate/est. calories.
* Indoor map & search; machine detail pages; real-time crowd badges.

**AI layer**

* Prompted program design using OpenAI (periodization + substitutions).
* Muscle coverage logic to visualize weekly plan and “what’s left” today.

**Data & signals**

* **Gym layout**: curated floorplans → machine IDs → locations (per floor).
* **Demand signal**: anonymized, time-windowed interaction events (e.g., “I’m heading to this machine,” “I started this set”) aggregated to produce a simple “busy now” indicator-no personal identity shown.
* **User profile**: goals, constraints, avoidances, injury flags.

**Backend**

* Realtime database for crowding metrics and floorplan metadata.
* Auth, analytics, and content updates (e.g., adding new machines/zones).

---

## Safety & privacy principles

* Aggregate demand in short windows (e.g., 20 minutes); **no live tracking of individuals**.
* Opt-in for any health data; store minimally; encrypt in transit and at rest.
* Clear “why this was recommended” explanations and easy overrides.

---

## Differentiators

* **Venue-aware coaching**: not just an AI plan, but one that knows your building’s layout and current congestion.
* **Queue-avoidance by design**: automatic alternatives to keep you moving.
* **Accessibility**: reduces cognitive load in a complex, multi-floor space.

---

## Success metrics

* ↓ Average wait time per session.
* ↓ Total “wandering minutes” between sets/floors.
* ↑ Workout completion rate vs. planned.
* ↑ User satisfaction (CSAT) and 7-day/30-day retention.

---

## MVP → V1 roadmap

**MVP (4–6 weeks of focused build)**

* Profile & onboarding
* Body-map weekly plan + AI daily routine (no live signals yet)
* Static indoor map with searchable machine locations
* Basic issue reporting & machine avoid list
* Simple demand proxy (e.g., voluntary “I’m using this” check-in)

**V1**

* Real-time crowd badges per machine/zone
* Dynamic rerouting with equivalent exercise graph
* Multi-floor wayfinding (stairs/elevator paths)
* Admin tools for staff (approve issue reports, mark machines down)

**Nice-to-haves later**

* Small-group workouts (“train with a friend nearby”)
* Readiness/recovery insights (via HealthKit)
* “Coach explains” mode with short videos for alternatives

---

## Open questions (to validate)

* What data can the facility share (floorplans, equipment list, maintenance status)?