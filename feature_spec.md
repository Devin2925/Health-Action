# Feature Spec

**Product**: `CareSwitch`  
**Goal**: Build a believable hackathon MVP that routes low-to-moderate acuity patient demand to the right next care lane and gives staff a structured handoff.

## 1. MVP Goal

The MVP must prove one workflow:

**Patient request in -> structured intake -> red-flag check -> route recommendation -> next action -> staff handoff -> ops visibility**

Do not build beyond that.

This should be implemented as a **staff-assisted patient-first** workflow:
- the patient can begin the request
- a caregiver may help complete it
- staff can take over or override at any point

## 2. Primary Demo Scope

Support only these scenario families:

1. Medication refill, no family doctor
2. Cough and cold symptoms
3. Urinary symptoms
4. Rash
5. Minor injury / back pain

Optional if time remains:

6. Anxiety / depression support
7. Child fever
8. Headache

## 3. Care Lanes

The routing engine should output exactly one primary lane:

- `emergency_department`
- `urgent_care`
- `same_day_clinic`
- `virtual_primary_care`
- `pharmacist_consult`
- `staff_callback`
- `self_care`

Each route should also include:
- short rationale
- warning signs
- confidence / safety note
- fallback option if the first route is unavailable

“Routed correctly” means:
- red flags are caught conservatively
- one clear next step is produced
- the result is operationally usable by staff
- the patient is not left at a dead end
- the system does not pretend to diagnose

## 4. User Types

### Patient user

Needs:
- simple intake
- clear next step
- plain-language explanation
- visible `Talk to a person now` fallback
- caregiver / proxy support

### Staff user

Needs:
- structured summary
- urgency signal
- override action
- callback / booking task

### Ops viewer

Needs:
- total requests
- requests by lane
- red-flag requests
- unresolved requests

## 5. Frontend Screens

### Screen 1: Landing / intake start

Purpose:
- start the care request
- explain this is not diagnosis

Content:
- short value prop
- disclaimer
- button to start intake
- large `Talk to a person now` button
- `I’m helping someone else` option
- quick demo scenario buttons

### Screen 2: Intake form / chat

Purpose:
- collect patient concern and key routing inputs

UX constraints:
- one question at a time
- large text and large tap targets
- plain language only
- minimal typing
- easy exit to human help

Fields:
- concern in plain language
- age group
- family doctor status
- symptom duration
- severity selector
- optional medication name
- postal code or region

Dynamic follow-up questions:
- complaint-specific questions based on selected concern

Examples:
- cough -> breathing difficulty, fever
- refill -> medication type, missed doses
- rash -> spread, fever, swelling
- injury -> weight-bearing, deformity

### Screen 3: Routing result

Purpose:
- show recommended lane
- explain why
- show warning signs

Content:
- route badge
- short rationale
- “what to do next”
- warning signs list
- fallback action if the first option is not available
- “send to staff” or “view handoff”

### Screen 4: Staff handoff

Purpose:
- convert patient intake into actionable workflow

Content:
- structured intake summary
- urgency level
- recommended lane
- override dropdown
- next action button
- mock booking / callback details
- note if caregiver or staff assistance was used

### Screen 5: Ops dashboard

Purpose:
- show population-health / operations value

Content:
- request volume
- route distribution
- red-flag count
- low-acuity request count
- unresolved requests
- top complaint categories

## 6. Backend Endpoints

Keep the API small.

### `POST /api/intake/parse`

Input:
- free-text patient concern
- optional structured fields

Output:
- normalized complaint category
- extracted fields
- suggested follow-up questions

### `POST /api/routing/evaluate`

Input:
- structured intake object

Output:
- route
- urgency
- rationale
- warning signs
- staff handoff summary

### `GET /api/dashboard/summary`

Output:
- total requests
- requests by route
- requests by complaint
- red-flag count
- unresolved count

### `GET /api/mock-options`

Input:
- route
- region

Output:
- mock next steps
- mock appointment options
- mock callback windows

## 7. Data Model

### Intake request

```json
{
  "request_id": "REQ-001",
  "patient_name": "optional for demo",
  "age_group": "18-34",
  "family_doctor": false,
  "postal_prefix": "V8V",
  "chief_concern": "I ran out of my blood pressure medication and I don't have a family doctor.",
  "complaint_category": "medication_refill",
  "duration": "2 days",
  "severity": "mild",
  "symptoms": ["missed medication"],
  "red_flags": [],
  "medication_name": "amlodipine"
}
```

### Routing result

```json
{
  "route": "pharmacist_consult",
  "urgency": "low",
  "rationale": "Medication refill request without red-flag symptoms is appropriate for pharmacist or primary care access support.",
  "warning_signs": [
    "chest pain",
    "severe headache",
    "shortness of breath"
  ],
  "staff_summary": "Patient without family doctor requesting refill of chronic BP medication. No emergency red flags reported. Recommend pharmacist consult or virtual primary care follow-up.",
  "next_steps": [
    "Pharmacist consult today",
    "Virtual primary care within 24 hours"
  ]
}
```

## 8. Routing Engine Design

Do not make the routing engine a black box.

Use a simple hybrid:

1. LLM or parser:
- map free text to complaint category
- extract structured fields
- draft explanation text

2. Rules engine:
- check red flags
- assign urgency
- map complaint + context to care lane

This is safer and easier to demo.

The parser can help structure language, but the rules engine should remain the routing authority.
If a case is ambiguous, default to a conservative lane or `staff_callback`.

## 9. Complaint Categories

The parser should map input to one of these:

- `medication_refill`
- `respiratory_minor`
- `urinary_symptoms`
- `skin_rash`
- `minor_injury`
- `back_pain`
- `mental_health_support`
- `headache`
- `child_fever`
- `other_review`

## 10. Red-Flag Rules

Use explicit deterministic rules.

### General emergency flags

- chest pain
- severe shortness of breath
- confusion
- fainting
- seizure
- severe allergic reaction
- uncontrolled bleeding

### Complaint-specific examples

Medication refill:
- refill + chest pain -> `emergency_department`
- refill + severe headache / neuro symptoms -> `same_day_clinic` or `emergency_department`

Respiratory:
- severe breathing trouble -> `emergency_department`
- mild cough/cold, stable -> `self_care` or `virtual_primary_care`

Urinary:
- fever + flank pain -> `urgent_care` or `emergency_department`
- mild dysuria -> `same_day_clinic` or `virtual_primary_care`

Rash:
- swelling / breathing trouble -> `emergency_department`
- mild localized rash -> `pharmacist_consult`

Injury:
- deformity / unable to bear weight -> `urgent_care` or `emergency_department`
- minor sprain -> `self_care` or `same_day_clinic`

## 11. Mock Availability Model

You do not need real scheduling integration.

Use a static or seeded set of options like:

```json
[
  { "lane": "pharmacist_consult", "name": "Downtown Pharmacist Consult", "time": "Today 3:30 PM" },
  { "lane": "virtual_primary_care", "name": "Virtual Same-Day Visit", "time": "Today 5:15 PM" },
  { "lane": "same_day_clinic", "name": "James Bay Same-Day Clinic", "time": "Tomorrow 9:00 AM" }
]
```

This is enough to make the route feel actionable.

## 12. How To Use The Victoria Dataset

Use the local synthetic data for:

### Complaint realism

Seed demo scenarios from top complaints in `encounters.csv`:
- headache
- cough and cold symptoms
- dizziness
- back pain
- abdominal pain
- anxiety/depression
- urinary symptoms
- skin rash

### Medication realism

Seed refill flows from top active meds in `medications.csv`:
- amlodipine
- metformin
- salbutamol
- escitalopram
- insulin glargine

### Dashboard realism

Use the encounter distributions to power charts:
- `19.6%` emergency encounters
- `42.7%` low-acuity emergency share
- top complaint categories

## 13. Recommended Demo Script

### Demo 1

Medication refill, no family doctor:
- patient enters concern
- system extracts refill intent
- no red flags
- route to pharmacist
- staff handoff created

### Demo 2

Cough and cold:
- patient enters symptoms
- system asks about fever and breathing
- mild case routed to virtual care
- red-flag version escalates to ED

### Demo 3

Rash:
- patient enters rash concern
- mild route to pharmacist
- severe swelling example escalates to ED

### Demo 4

Ops dashboard:
- show aggregate requests
- show route mix
- show low-acuity demand that can be absorbed upstream

## 14. Build Order

### Phase 1

- intake form
- route result page
- hard-coded scenarios

### Phase 2

- rules engine
- structured handoff screen
- mock availability options

### Phase 3

- dashboard
- seeded data from local CSVs
- polish and pitch flow

## 15. Tech Decisions

Choose the fastest stack your team can ship.

Practical option:
- frontend: Next.js or React
- backend: simple Node / Python API
- data: local JSON seeded from CSV summaries
- AI: one parsing/summarization call only where useful

Do not spend time on:
- auth
- databases unless already set up
- complex state management
- production integrations

## 16. What Success Looks Like Tomorrow

The MVP is successful if a judge can see:

1. A realistic patient request enter the system
2. A clear, safe route come out
3. A staff workflow become easier
4. A system-level dashboard show demand patterns

That is enough to prove the concept.

The MVP is not successful if:
- patients must fill out a long form before getting help
- the route sounds like diagnosis
- staff have to redo intake from scratch
- there is no fallback or human-help path
