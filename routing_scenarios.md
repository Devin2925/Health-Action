# Routing Scenarios

**Purpose**: Concrete patient flows for the `CareSwitch` MVP  
**Scope**: Low-to-moderate acuity front-door demand with explicit red-flag escalation  
**Context**: Victoria-area hackathon using local synthetic encounter and medication patterns

## Routing Lanes

The MVP should only route to these lanes:

- `Emergency department`
- `Urgent care`
- `Same-day clinic`
- `Virtual primary care`
- `Pharmacist consult`
- `Staff callback / nurse review`
- `Self-care with warning signs`

## Core Routing Logic

Every scenario uses the same basic flow:

1. Patient enters concern in plain language
   or a caregiver / staff member starts on their behalf
2. System extracts structured fields
- age
- symptom / issue
- duration
- severity
- red flags
- family doctor status
- location / access constraints

3. Rules engine decides:
- Is there an emergency red flag?
- Is this same-day but non-emergency?
- Is a pharmacist or virtual lane enough?
- Does staff need to review manually?

4. System outputs:
- recommended lane
- short explanation
- warning signs
- staff handoff summary
- fallback if the first route is unavailable

Important product rule:

This should not behave like a self-serve AI diagnosis flow.
It should behave like a patient-friendly intake that can always hand off to a person.

## Scenario 1: Medication Refill, No Family Doctor

### Patient input

“I ran out of my blood pressure medication and I don’t have a family doctor.”

### Structured intake

- issue: medication refill
- medication type: chronic medication
- family doctor: no
- symptoms: none / mild
- duration since missed dose: ask 1 to 2 questions

### Red flags

Escalate if:
- chest pain
- severe shortness of breath
- fainting
- severe headache
- confusion

### Routing

- No red flags: `Pharmacist consult` or `Virtual primary care`
- Some concerning symptoms: `Same-day clinic`
- Major red flags: `Emergency department`

### Why this is good for MVP

- easy to explain
- uses medication data naturally
- strong real-world relevance
- safe if framed as access support, not diagnosis
- good candidate for caregiver-assisted intake

## Scenario 2: Asthma Inhaler Refill Plus Mild Breathing Symptoms

### Patient input

“I’m almost out of my inhaler and I’ve been wheezing a bit today.”

### Structured intake

- issue: medication access + respiratory symptoms
- active medication context: `salbutamol`
- breathing difficulty: mild / moderate / severe
- speaking in full sentences: yes/no

### Red flags

Escalate if:
- severe shortness of breath
- blue lips
- unable to speak in full sentences
- worsening chest tightness

### Routing

- Mild symptoms, stable: `Same-day clinic` or `Virtual primary care`
- Medication question only, stable: `Pharmacist consult`
- Severe symptoms: `Emergency department`

### MVP value

- combines clinical-AI style intake with operational routing
- ties directly to common active meds in the dataset

## Scenario 3: Cough and Cold Symptoms

### Patient input

“I’ve had a cough and cold for three days and I’m not sure if I need the ER.”

### Structured intake

- issue: cough / cold
- duration
- fever
- breathing difficulty
- age band
- family doctor access

### Red flags

Escalate if:
- severe breathing trouble
- chest pain
- confusion
- dehydration
- infant / frail elder with worsening symptoms

### Routing

- Mild uncomplicated symptoms: `Self-care with warning signs` or `Pharmacist consult`
- Needs assessment but stable: `Virtual primary care`
- Worsening or moderate symptoms: `Same-day clinic`
- Severe symptoms: `Emergency department`

### Why it matters

- one of the most common complaints in the local encounter data
- easy for judges to understand
- works well with one-question-at-a-time intake

## Scenario 4: Urinary Symptoms

### Patient input

“It burns when I pee and I need help today.”

### Structured intake

- issue: urinary symptoms
- fever
- flank pain
- pregnancy flag if relevant
- blood in urine
- duration

### Red flags

Escalate if:
- fever plus back/flank pain
- vomiting
- signs of sepsis or severe illness
- severe pain

### Routing

- Mild uncomplicated symptoms: `Same-day clinic` or `Virtual primary care`
- Needs quick triage and no booking available: `Staff callback / nurse review`
- Severe symptoms or red flags: `Urgent care` or `Emergency department`

### MVP value

- common enough in the data
- very clear routing tree
- easy to route to staff review when ambiguous

## Scenario 5: Rash With No Family Doctor

### Patient input

“I have a rash on my arm and no family doctor.”

### Structured intake

- issue: skin rash
- duration
- fever
- breathing issues
- swelling
- spread
- medication allergy question

### Red flags

Escalate if:
- facial swelling
- trouble breathing
- rapidly spreading rash with fever
- severe pain

### Routing

- Mild rash: `Pharmacist consult`
- Needs clinician review but stable: `Virtual primary care`
- More urgent but not crashing: `Same-day clinic`
- Severe allergic or systemic signs: `Emergency department`

### MVP value

- common, visualizable, easy to demo

## Scenario 6: Anxiety or Depression Support

### Patient input

“I’m really anxious and I need help.”

### Structured intake

- issue: mental health support
- immediate safety risk
- suicidal ideation / self-harm screening
- panic symptoms
- current meds such as `escitalopram` or `sertraline`

### Red flags

Escalate if:
- active self-harm risk
- suicidal intent
- psychosis
- inability to stay safe

### Routing

- Active safety risk: `Emergency department`
- Distressed but not immediately unsafe: `Staff callback / nurse review` or `Virtual primary care`
- Medication lapse plus distress: `Same-day clinic`

### MVP caution

- keep this narrow
- do not claim psychiatric triage
- position as safe escalation and access support
- likely requires human-help option more than other scenarios

## Scenario 7: Minor Back Pain

### Patient input

“My lower back has been hurting for two days.”

### Structured intake

- issue: back pain
- trauma or no trauma
- numbness
- weakness
- bladder/bowel symptoms
- fever

### Red flags

Escalate if:
- trauma
- inability to walk
- new numbness / weakness
- bowel or bladder dysfunction
- fever with severe pain

### Routing

- Mild uncomplicated pain: `Self-care with warning signs`
- Needs evaluation: `Same-day clinic` or `Virtual primary care`
- Injury / concerning symptoms: `Urgent care`
- Severe neuro red flags: `Emergency department`

### Why this works

- back pain is common in the local data
- easy branching logic

## Scenario 8: Minor Injury / Sprain

### Patient input

“I twisted my ankle and it hurts to walk.”

### Structured intake

- issue: injury from fall / sprain
- deformity
- open wound
- ability to bear weight
- swelling
- numbness

### Red flags

Escalate if:
- obvious deformity
- severe swelling
- open fracture concern
- unable to bear weight
- head injury

### Routing

- Mild injury: `Urgent care` or `Same-day clinic`
- Minor strain: `Self-care with warning signs`
- Severe injury signs: `Emergency department`

### MVP value

- easy for users and judges to follow
- gives clear reasons for route selection

## Scenario 9: Child Fever

### Patient input

“My 5-year-old has a fever and cough.”

### Structured intake

- issue: pediatric fever
- age
- fever duration
- hydration
- breathing
- lethargy
- rash

### Red flags

Escalate if:
- breathing difficulty
- dehydration
- lethargy
- seizure
- infant-risk pattern

### Routing

- Mild and stable: `Virtual primary care` or `Same-day clinic`
- Parent needs reassurance + no red flags: `Self-care with warning signs`
- Red flags: `Emergency department`

### Why it matters

- pediatric low-acuity ED demand is well documented in Canadian data
- strong story for avoidable ER use

## Scenario 10: Headache

### Patient input

“I have a bad headache and I’m not sure where to go.”

### Structured intake

- issue: headache
- severity
- duration
- sudden onset
- neuro symptoms
- fever / neck stiffness
- prior migraine history

### Red flags

Escalate if:
- worst headache of life
- sudden thunderclap onset
- neuro deficit
- confusion
- fever with neck stiffness

### Routing

- Mild recurrent headache / migraine history: `Virtual primary care` or `Same-day clinic`
- Moderate but stable: `Same-day clinic`
- Severe neurologic red flags: `Emergency department`

### MVP caution

- use this as a strong routing example
- keep the rules conservative

## Recommended MVP Scenario Set

If time is tight, build only 5 first:

1. Medication refill, no family doctor
2. Cough and cold symptoms
3. Urinary symptoms
4. Rash
5. Minor injury / back pain

Then add:

6. Anxiety / depression support
7. Child fever
8. Headache

## What The Demo Needs To Show

For every scenario, the UI should show:

1. Plain-language patient input
2. Structured intake fields extracted by AI
3. Red-flag check
4. Recommended care lane
5. Why this route was chosen
6. What the patient should do next
7. Staff handoff summary
8. `Talk to a person now` option

## Elder-Friendly Scenario Rules

For seniors, caregivers, and low-health-literacy users:
- prefer short prompts over open text
- do not require the patient to know care-lane names
- let staff complete structured fields behind the scenes
- make the route explanation concrete:
  `Go here next`
  `Here is why`
  `Here is when to get urgent help`

## What Makes This Credible

This MVP is credible because it does not try to:
- diagnose
- replace clinicians
- predict outcomes with black-box models

It only tries to:
- structure intake
- detect obvious red flags
- route to the right access lane
- hand off cleanly to staff

That is realistic for a hackathon and aligned with the problem.
