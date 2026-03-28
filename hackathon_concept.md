# Hackathon Concept

**Working name**: `CareSwitch`  
**Tagline**: Turn fragmented patient demand into the right next care action before it becomes ER overflow.

## 1. The Problem

Healthcare does not just have a staffing problem or a technology problem.

It has a **front-door problem**.

Patients enter the system through fragmented channels:
- phone calls
- walk-ins
- referral notes
- clinic portals
- virtual care requests
- emergency departments

The system then struggles to answer a simple question:

**What is the right next step for this patient, given their urgency and the actual care capacity available?**

When that question is not answered well:
- patients default to the ER
- intake teams manually re-route people all day
- clinicians get the wrong demand in the wrong queue
- hospitals absorb preventable overflow
- leaders see rising wait times and poor access

## 2. The Product

`CareSwitch` is an AI-assisted access and intake orchestration layer.

It helps health systems:
- collect patient need once
- classify the request safely
- route the patient to the right care lane
- generate a handoff or booking-ready next step
- surface population-level demand patterns to operations teams

This is not an AI doctor.

It is a **care orchestration layer** for the front door of the system.

## 3. Who It Is For

### Primary user

Frontline access and coordination staff:
- centralized intake teams
- referral coordinators
- nurse triage teams
- clinic schedulers
- front desk staff

### Secondary user

Patients who:
- do not know where to go
- do not have a family doctor
- need same-day or near-term care
- are at risk of defaulting to the ER
- may need caregiver or staff assistance to complete intake

### Buyer / adopter

- clinic networks
- centralized intake programs
- health authorities
- access and operations teams

## 4. User Stories

### Patient story

“I have a health issue, but I do not know whether I should use urgent care, virtual care, a pharmacist, a family doctor, or the ER.”

### Staff story

“I spend my day manually sorting incoming requests, asking the same questions, and redirecting patients between disconnected channels.”

### System leader story

“We have demand pressure everywhere, but no clear way to see where it should go or where we are failing people early.”

## 5. What CareSwitch Does

For each patient request, the system:

1. Collects structured intake
- reason for visit
- symptoms / concern
- urgency cues
- location
- timing constraints
- whether they have a family doctor

2. Classifies the request into a care lane
- self-care
- pharmacist
- nurse practitioner
- virtual care
- family doctor / primary care
- urgent care
- emergency department guidance

3. Produces the next action
- booking request
- staff handoff
- referral task
- escalation guidance

4. Feeds operations insight back to the system
- what demand is arriving
- what lanes are overloaded
- where people are getting routed
- where unresolved demand remains

## 5A. What “Routed Correctly” Means

For this product, routed correctly does **not** mean perfect medical classification.

It means:
- red flags are caught conservatively
- the patient gets one clear next step
- the route matches a real care lane the system can support
- there is no dead-end recommendation
- staff can review, override, and trust the handoff

The product should optimize for:
- safety
- clarity
- reduced rework
- operational usefulness

Not for:
- diagnosis
- autonomous triage
- “AI accuracy” as the main story

## 6. Why This Wins

This idea is strong because it sits upstream of multiple failures at once:
- access failure
- coordination failure
- admin burden
- avoidable ER traffic
- poor system visibility

It also bridges both hackathon tracks:

### Clinical AI angle

It supports individual next-step decisions for one patient at a time.

### Population health angle

It reveals demand patterns across many patients so systems can see:
- unattached patient pressure
- avoidable ER demand
- demand by care lane
- unresolved access gaps

## 7. Demo Flow

### Screen 1: Patient intake

The patient enters:
- reason for visit
- symptoms or concern
- duration
- location
- whether they have a family doctor
- preferred care mode

Important product posture:
- this should be a **staff-assisted patient-first** flow
- the patient can start it
- staff or a caregiver can finish or override it
- there should always be a visible path to human help

Example scenario:
- “I have a painful rash and no family doctor.”

### Screen 2: Routing decision

The system shows:
- recommended care lane
- plain-language reason
- red-flag warning if needed
- confidence / safety disclaimer
- fallback if the first route is unavailable

Example output:
- `Recommended next step: pharmacist consult or virtual same-day visit`
- `Why: low-acuity skin issue, no emergency red flags, no attached primary care access`

### Screen 3: Staff handoff

The staff view shows:
- structured intake summary
- urgency flag
- recommended destination
- override controls
- booking or callback action

### Screen 4: Population dashboard

The dashboard shows:
- incoming requests by type
- avoidable ER-risk requests
- unattached patient demand
- unresolved requests
- time-to-next-action

## 7A. Elder-Friendly UX Rules

The patient-facing experience should assume:
- low health literacy
- possible hearing or vision issues
- limited digital confidence
- possible caregiver involvement

Design rules:
- one question at a time
- large text and large tap targets
- plain language instead of medical jargon
- always-visible `Talk to a person now` option
- caregiver / proxy mode
- minimal typing
- voice-friendly or phone-like interaction where possible

## 8. Sample Demo Scenarios

### Scenario A: Low-acuity medication issue

- Patient has a refill issue
- Routed to pharmacist or virtual care
- Staff can confirm and hand off quickly

### Scenario B: Moderate same-day issue

- Patient has a minor injury and no family doctor
- Routed to urgent care or NP
- Staff sees the next appropriate path

### Scenario C: Red-flag escalation

- Patient reports chest pain or serious warning signs
- System stops normal routing and shows immediate ED guidance
- Staff view highlights emergency escalation

## 9. What To Build In 24 Hours

Keep scope narrow.

### Must-have

- Intake form
- Routing logic
- Staff handoff screen
- Population dashboard with mock metrics
- human-help fallback on every patient-facing step

### Nice-to-have

- Mock booking flow
- Referral queue simulation
- Transcript-to-intake parser from call notes or referral text

### Do not build

- full diagnosis engine
- EMR integration
- live hospital integration
- complex predictive modeling

## 10. Data Inputs You Can Fake Or Simulate

For the demo, use mock data for:
- care lane options
- next available appointments
- patient requests
- routing rules
- unresolved demand counts

You do not need real clinical integration to prove the concept.

## 11. Technical Shape

A simple build could look like:

- Frontend: intake form + staff dashboard + ops dashboard
- Backend: routing rules + mock capacity data + simple request store
- AI use:
  - convert messy patient language into structured intake
  - summarize handoff notes
  - explain routing in plain language

Keep the actual routing logic transparent and rule-based for the demo.

## 12. Safety Positioning

This is critical.

Do not say:
- “AI diagnoses patients”
- “AI replaces triage nurses”
- “AI makes clinical decisions”

Say:
- “AI structures intake”
- “AI supports routing”
- “AI assists staff with the next step”
- “Staff can override every recommendation”
- “This helps you find the safest next step, not diagnose your condition”

## 13. Judge Pitch

### Short version

Healthcare’s biggest hidden failure is the front door. Patients do not know where to go, staff spend hours re-routing demand, and hospitals absorb preventable overflow. CareSwitch turns one patient request into the right next care action, while giving health systems visibility into demand they currently cannot coordinate well.

### One-line version

`CareSwitch` is an AI-assisted care access layer that routes patients to the right next step and helps systems see where demand is breaking access.

## 14. Why It Fits Both Tracks

### For clinical AI

The product supports patient-level next-step decisions:
- what level of care
- what urgency
- what handoff

### For population health

The product aggregates demand across patients:
- who is unattached
- what requests are unresolved
- where avoidable ER demand is forming
- which care lanes are overloaded

This gives you a single concept that can speak to both tracks without sounding forced.

## 15. Real Problem Statement

**When healthcare demand enters through fragmented, low-visibility channels, patients get lost, staff waste time on manual routing, clinicians absorb the wrong work, and hospitals take the overflow.**

`CareSwitch` addresses that failure at the point where it begins.

## 16. Final Positioning

If you need one sentence to anchor the whole project, use this:

**We are not building an AI doctor. We are building an AI care orchestration layer that helps health systems turn fragmented demand into the right next care action.**

Better internal product framing:

**CareSwitch is a staff-assisted access tool with a patient-friendly front end, not a self-serve AI triage tool.**

## 17. Victoria Synthea Dataset Insights

The local synthetic dataset gives us a practical way to shape the MVP around believable Victoria-area demand instead of guessing.

### Dataset snapshot

From `/Users/devinmcnair/Desktop/hackathon/Data Sources for Hackathon/hackathon-data/track-1-clinical-ai/synthea-patients/`:

- `patients.csv`: 2,000 synthetic patients
- `encounters.csv`: 10,000 encounters
- `medications.csv`: 5,000 medication records

Local realism in the data:
- Facilities include `Royal Jubilee Hospital`, `Victoria General Hospital`, and `Saanich Peninsula Hospital`
- Postal codes are concentrated in Victoria-area prefixes like `V8X`, `V8V`, `V8S`, `V8W`, `V8N`, `V8T`, `V8P`

### Encounter patterns that matter for CareSwitch

Encounter mix:
- `55.4%` outpatient
- `24.9%` inpatient
- `19.6%` emergency

Emergency acuity:
- `42.7%` of emergency encounters are triage level `4` or `5`
- That means a large share of ED demand in this synthetic local dataset is lower acuity and plausibly routeable upstream

Top chief complaints across all encounters:
- headache: `1,336`
- cough and cold symptoms: `1,227`
- dizziness: `970`
- shortness of breath: `896`
- back pain: `801`
- abdominal pain: `797`
- anxiety/depression: `678`
- chest pain: `606`
- nausea and vomiting: `590`
- urinary symptoms: `475`
- skin rash: `385`
- wound/laceration: `369`
- injury from fall: `364`

Top emergency complaints:
- headache: `257`
- cough and cold symptoms: `245`
- dizziness: `207`
- shortness of breath: `176`
- back pain: `155`
- abdominal pain: `155`
- anxiety/depression: `139`
- nausea and vomiting: `114`
- chest pain: `111`
- urinary symptoms: `80`
- injury from fall: `77`
- skin rash: `77`

Key planning insight:
- In this dataset, `56.3%` of emergency encounters are both:
  - from a complaint bucket that is potentially routeable in a front-door workflow
  - and triage level `3`, `4`, or `5`

That does not mean they should all be diverted from ED in real life.
It does mean we have a strong synthetic basis for a demo centered on **avoidable or better-managed front-door demand**.

### Medication patterns that matter

Active medication records: `3,014`

Top active medications:
- amoxicillin: `279`
- acetaminophen: `278`
- prednisone: `198`
- insulin glargine: `152`
- ibuprofen: `152`
- omeprazole: `143`
- escitalopram: `138`
- sitagliptin: `130`
- salbutamol: `127`
- amlodipine: `126`
- sertraline: `125`
- gabapentin: `122`
- metformin: `120`

What this gives us for the MVP:
- medication refill and medication-access scenarios are believable
- chronic disease routing is believable
- respiratory care scenarios are believable
- mild mental health support and follow-up scenarios are believable

### Best scenarios to demo from the local data

Based on the encounter and medication distribution, the strongest demo scenarios are:

1. Medication refill / medication access
- use active meds like `metformin`, `amlodipine`, `escitalopram`, `salbutamol`
- route to pharmacist, virtual primary care, or clinic callback depending on urgency

2. Cough / cold / respiratory symptoms
- very common in the encounter data
- route low-risk cases to virtual care, pharmacist, or same-day clinic
- escalate shortness of breath red flags

3. Urinary symptoms
- common and easy to model
- route to same-day clinic, NP, virtual care, or urgent care depending on severity

4. Skin rash
- common enough for the dataset
- route to pharmacist, virtual care, or urgent care depending on red flags

5. Anxiety / depression support
- highly visible in the encounter data
- route to crisis line / ED for danger
- otherwise route to virtual mental health intake, same-day primary care, or callback

6. Minor injury / back pain
- common and operationally relevant
- route to urgent care, same-day clinic, or self-care guidance depending on severity

### Scenarios to avoid for the hackathon MVP

These appear in the data but are worse choices for tomorrow’s build:
- chest pain
- acute myocardial infarction
- appendicitis
- severe shortness of breath

Reason:
- they are useful as red-flag escalation examples
- they are bad as the core value story because the system should mostly escalate, not optimize routing

## 18. How We Can Actually Use The CSVs In The Product

We should use the dataset in three ways.

### 1. Build realistic patient cases

Use real distributions from `encounters.csv` and `medications.csv` to create:
- seeded patient stories
- common intake types
- realistic care-lane frequencies

This makes the demo feel evidence-based rather than invented.

### 2. Power the operations dashboard

We can use encounter records to show:
- demand by complaint
- demand by facility
- emergency vs outpatient volumes
- low-acuity emergency share
- unresolved or redirected demand

This strengthens the population-health side of the concept.

### 3. Support routing logic

Use complaint + medication context to produce believable routing examples:
- `salbutamol` + cough -> virtual care or same-day assessment, with escalation path
- `metformin` refill request -> pharmacist or primary care refill lane
- `escitalopram` lapse + anxiety symptoms -> mental health callback or same-day virtual care
- `skin rash` + no red flags -> pharmacist / virtual lane

## 19. MVP Routing Lanes We Can Implement Right Now

A realistic tomorrow build can support these lanes:

- `Emergency department`
- `Urgent care`
- `Same-day clinic`
- `Virtual primary care`
- `Pharmacist consult`
- `Nurse / staff callback`
- `Self-care with warning signs`

That is enough for a strong demo.

## 20. Narrowest Build That Still Wins

If we want the highest odds of shipping on time, the best scope is:

**CareSwitch for low-to-moderate acuity front-door demand in Victoria**

Supported complaint families:
- medication refill / medication access
- cough and cold symptoms
- urinary symptoms
- skin rash
- anxiety / depression support
- minor injury / back pain

Routing behavior:
- ask a few structured intake questions
- check simple red-flag rules
- map to one of 6 to 7 care lanes
- produce a staff handoff and mock next-step booking option

This is implementable now and directly supported by the local synthetic data.
