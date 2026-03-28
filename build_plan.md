# Build Plan

**Product**: `CareSwitch`  
**Build mode**: 1-day hackathon MVP  
**Source basis**: all `active/consensus/*.md` planning docs

## 1. Build Goal

Build a narrow, believable MVP that proves this claim:

**CareSwitch helps health systems turn fragmented low-to-moderate acuity patient demand into one safe, clear next care action before it becomes ER overflow or manual routing work.**

The build must show:
- patient-friendly intake
- safe rules-based routing
- human-assisted handoff
- operational visibility

It must **not** try to prove:
- diagnosis
- autonomous clinical triage
- production-grade integration

## 2. What The Demo Must Prove

The demo has to make 4 things obvious to judges:

1. The problem is real
- patients do not know where to go
- staff spend time manually sorting demand
- wrong-door entry creates downstream overload

2. The workflow is better
- one request enters once
- the system structures it
- the system checks warning signs
- the patient gets one clear next step
- staff get a usable handoff

3. The product is safe
- red flags escalate conservatively
- the system does not diagnose
- staff can override
- there is always a human-help path

4. The concept scales beyond one patient
- the dashboard shows demand patterns
- the system makes operational bottlenecks visible

## 3. Final MVP Scope

Build only this workflow:

**Patient or caregiver starts intake -> structured intake -> rules engine -> route + rationale + warning signs -> staff handoff -> ops dashboard**

### In scope

- staff-assisted patient-first intake
- one-question-at-a-time UX
- `Talk to a person now` path
- caregiver / proxy mode
- 5 core scenario families
- 7 care lanes
- deterministic red-flag rules
- mock next-step / booking options
- staff override
- ops dashboard with seeded local metrics

### Out of scope

- diagnosis
- EMR integration
- real scheduling integration
- authentication
- persistent production data model
- advanced predictive AI
- broad symptom coverage

## 4. Must-Have Features

These are non-negotiable.

### 1. Patient intake

Must support:
- plain-language concern
- one question at a time
- large clear controls
- `Talk to a person now`
- `I’m helping someone else`

### 2. Routing engine

Must:
- map to one complaint category
- evaluate explicit red flags
- output one primary route
- include rationale
- include warning signs
- include fallback if first route unavailable

### 3. Staff handoff

Must show:
- structured intake summary
- urgency / red-flag status
- recommended route
- override option
- next action

### 4. Ops dashboard

Must show:
- request counts
- route distribution
- red-flag requests
- unresolved requests
- complaint mix
- low-acuity front-door demand story

## 5. Nice-To-Have Features

Only do these after the must-haves work.

- transcript-to-intake parsing
- richer mock booking flow
- voice input
- route history / case timeline
- more than 5 scenarios
- richer Victoria facility mapping

## 6. Core Scenarios To Build

Build these first because they are common, understandable, and safe for a routing MVP:

1. Medication refill, no family doctor
2. Cough and cold symptoms
3. Urinary symptoms
4. Rash
5. Minor injury / back pain

These scenarios best support the story that:
- many requests are not diagnosis problems
- they are routing and next-step problems

## 7. Care Lanes To Support

The app should route only to:

- `Emergency department`
- `Urgent care`
- `Same-day clinic`
- `Virtual primary care`
- `Pharmacist consult`
- `Staff callback`
- `Self-care with warning signs`

This is enough variety to prove value without exploding complexity.

## 8. Product Positioning During The Demo

Always frame it as:

**A staff-assisted access orchestration tool**

Do not frame it as:

- AI doctor
- AI triage nurse
- symptom diagnosis engine

Use these phrases:

- “helps find the right next step”
- “checks for warning signs”
- “creates a clean handoff”
- “helps staff route requests faster”
- “improves front-door access”

## 9. UX Rules

The patient-facing experience must be simple enough for an elderly, low-literacy user.

Rules:
- one question at a time
- very little typing
- plain-language labels
- large tap targets
- obvious emergency escalation
- always-visible human-help option
- caregiver mode from the first screen

The app should never assume the patient knows:
- what urgent care means
- what a care lane is
- how to describe symptoms clinically

## 10. Routing Rules Philosophy

The routing engine must optimize for:
- safety
- clarity
- operational usefulness

Not for:
- maximum automation
- sophisticated diagnostic inference

Definition of correct routing:

**Red flags are caught, one safe and usable next step is produced, there is no dead end, and staff do not need to restart the case from scratch.**

Implementation principle:
- parser helps structure language
- rules engine makes the actual route decision
- ambiguity defaults to conservative routing or staff review

## 11. Local Data Use

Use the Victoria synthetic data to make the demo feel grounded.

### Use `encounters.csv` for:

- complaint frequency
- emergency vs outpatient demand mix
- low-acuity demand story
- facility names like Royal Jubilee and Victoria General

### Use `medications.csv` for:

- believable refill scenarios
- chronic medication scenarios
- asthma / inhaler use
- mental health medication support examples

### Use in the dashboard

Display seeded metrics that support the story:
- high front-door demand
- routeable low-acuity cases
- complaint distribution
- avoidable manual sorting burden

## 12. App Structure

### Frontend

Build 5 screens:

1. Landing
2. Intake
3. Route result
4. Staff handoff
5. Ops dashboard

### Backend

Build 4 simple API surfaces:

1. parse intake
2. evaluate route
3. return mock next-step options
4. return dashboard summary

### Data

Use local JSON or in-memory seeded data for:
- scenarios
- complaint categories
- red-flag rules
- mock next-step options
- dashboard metrics

## 13. Build Sequence

### Step 1. Lock the story

Before coding, confirm:
- product name
- 5 core scenarios
- 7 care lanes
- exact demo script

### Step 2. Build the intake and route result

Ship first:
- landing page
- intake flow
- route result page

This is the core experience.

### Step 3. Build the rules engine

Add:
- complaint classification
- red-flag checks
- route selection
- rationale generation
- fallback route

### Step 4. Build the staff handoff

Add:
- structured summary
- override
- next action
- mock callback / booking detail

### Step 5. Build the ops dashboard

Add:
- route counts
- complaint mix
- red-flag counts
- unresolved demand
- local synthetic metrics

### Step 6. Polish for demo

Polish only:
- large buttons
- clean route badges
- short copy
- scenario switching
- seeded examples

## 14. Recommended Timeline

### Block 1: Product lock and data prep

Goal:
- confirm scope
- seed scenarios
- seed local metrics

Output:
- final scenario JSON
- route rules table
- dashboard sample data

### Block 2: Core UI and routing

Goal:
- landing
- intake
- route result
- functioning rules engine

Output:
- end-to-end patient flow for one scenario

### Block 3: Handoff and dashboard

Goal:
- staff screen
- ops screen
- mock options

Output:
- complete demoable workflow

### Block 4: Demo polish

Goal:
- tighten copy
- reduce friction
- test the 3 strongest scenarios
- make judge narrative obvious

Output:
- reliable demo sequence

## 15. Demo Order

Show the product in this order:

### 1. Start with the problem

Say:
- patients default to the ER because the front door is fragmented
- staff waste time manually routing demand
- access fails before care even starts

### 2. Show a low-acuity scenario

Use:
- medication refill, no family doctor

Why:
- easy to understand
- clear route
- strong non-ER story

### 3. Show a moderate scenario

Use:
- cough and cold or urinary symptoms

Why:
- shows the system can distinguish between self-care, pharmacist, clinic, and urgent care

### 4. Show a red-flag escalation

Use:
- severe breathing symptoms or chest-pain-style warning case

Why:
- proves the product is conservative and safe

### 5. End with the dashboard

Why:
- closes the loop from one patient to system-level value
- strengthens the population-health story

## 16. Evidence Of Market Fit

Your demo should reinforce these truths from the planning work:

- the front door is the real bottleneck
- access and routing are active system priorities
- staff need less manual sorting, not another dashboard-only product
- a narrow, usable tool is more credible than a broad AI platform
- elderly and low-literacy usability matter for adoption

What makes this feel like market fit:
- it solves a real workflow
- it fits current operations
- it avoids risky clinical claims
- it reduces friction for both patients and staff

## 17. What To Cut First If Time Gets Tight

Cut in this order:

1. voice input
2. transcript parsing
3. extra scenarios beyond the core 5
4. advanced dashboard charts
5. rich booking simulation

Do not cut:
- intake
- routing rules
- red-flag handling
- staff handoff
- human-help fallback

## 18. Final Build Standard

The MVP is ready if:

- a confused patient can start the flow
- a caregiver can use it
- a staff member can trust the handoff
- a judge can understand the routing decision
- a red-flag case escalates safely
- the dashboard shows why this matters at system level

If those are true, the project is strong enough to demo.
