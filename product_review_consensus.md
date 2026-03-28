# Product Review Consensus

**Input docs reviewed**:
- `problem_first_breakdown.md`
- `hackathon_concept.md`
- `routing_scenarios.md`
- `feature_spec.md`

**Review method**: 5-agent stochastic consensus  
**Date**: 2026-03-27

## Overall Verdict

**Promising but needs changes**

All 5/5 reviewers agreed on this.

The concept is strong because it targets a real systems bottleneck and keeps the MVP narrow.

The main issue is not the core idea.
The main issue is product posture:
- it must feel more human-assisted
- it must define “correct routing” carefully
- it must be usable by low-literacy and elderly users

## What “Routed Correctly” Should Mean

Reviewers converged on this definition:

**A patient is routed correctly when the system catches red flags, chooses one safe and operationally usable next step, avoids dead ends, and gives staff or the patient a clear action without pretending to diagnose.**

That means:
- safety first
- conservative escalation
- one primary route
- one fallback if unavailable
- no diagnosis claims
- no “accurate classification” framing

Important nuance:

This product should not optimize for “perfect medical classification.”
It should optimize for:
- not missing danger
- reducing rework
- producing a real next step
- being trusted by staff

## Consensus Strengths

### 1. The docs are directionally aligned

All reviewers said the docs are mostly aligned.

Shared through-line:
- fragmented front door is the real problem
- the product should improve demand-to-capacity matching
- routing should be narrow, rules-based, and safe
- the MVP should avoid diagnosis

### 2. The MVP scope is good

Reviewers consistently liked:
- deterministic red-flag rules
- one primary route
- clear handoff workflow
- narrow low-to-moderate acuity scope

Interpretation:
- this is credible for a hackathon
- it is more defensible than a generic symptom checker

### 3. It solves a real operational pain point

The concept is strongest when framed as:
- front-door orchestration
- booking/handoff support
- reduction in manual routing work

Not as:
- clinical AI diagnosis
- autonomous triage

## Consensus Risks

### 1. The patient experience may still be too hard

All 5/5 reviewers independently flagged this.

Big risk:
- too many questions
- too much reading
- symptom language may be too clinical
- elderly users may not trust or understand the care lanes

### 2. “AI-assisted” is slightly over-positioned

Reviewers saw tension between:
- the concept language, which sounds AI-heavy
- the MVP, which is rightly rules-based and staff-centered

Implication:
- the concept should be pitched as orchestration and structured intake
- not as intelligent medical reasoning

### 3. The system could accidentally add friction

Several reviewers pointed to the same failure mode:

If the tool makes patients repeat themselves before they get help, it becomes another intake layer instead of a front-door fix.

That would kill adoption.

## Biggest Usability Lesson

The clearest consensus finding:

**This should not be a self-serve form-first product for elderly or low-literacy users.**

All 5/5 reviewers converged on:
- phone-first or voice-friendly option
- one question at a time
- large text
- plain language
- always-visible “talk to a person now” fallback

## Recommended Product Posture

### Best posture for the MVP

**Staff-assisted patient-first**

All 5/5 reviewers chose this.

What that means:
- the patient can start the intake
- but the system assumes a staff member may finish, confirm, or override it
- the safest path is always available

This is better than:
- fully patient-first self-service
- staff-only back-office tooling

Because it keeps:
- patient accessibility
- staff trust
- operational credibility

## Product Changes To Make Now

### 1. Add a “talk to a person now” path everywhere

This should be visible on every intake screen.

### 2. Make the intake one-question-at-a-time

Do not use a dense form.

Use:
- one question
- one answer
- one clear next step

### 3. Add caregiver proxy mode

Essential for:
- seniors
- parents
- people calling for someone else

### 4. Reframe the product copy

Use language like:
- “helps you find the right next step”
- “helps staff route requests faster”
- “checks for warning signs”

Avoid language like:
- “AI decides where you should go”
- “AI triages you”

### 5. Define fallback behavior

Every route should include:
- primary next step
- fallback if not available
- escalation warning

Without this, routing is incomplete.

## Recommended Definition Of Success

Do not define success as:
- route accuracy
- AI quality
- smartness

Define success as:
- fewer repeated handoffs
- one clear next step per request
- red flags escalated safely
- less manual triage work
- easier access for confused patients

## Final Recommendation

These docs are good enough to continue with, but only if you make one major adjustment:

**Build CareSwitch as a staff-assisted access tool with a patient-friendly front end, not as a self-service AI router.**

That product is:
- safer
- more believable
- more usable for your grandma
- and more likely to win judges because it feels operationally real
