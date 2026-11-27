Status: brainstorm
Topics: openchart-clinical-delta-marley
Date: 2026-11-27

# Delta C5 — Rehabilitation & Physiotherapy Module (Marley's Lead)

## What the capability is

A clinical module built around repeated therapeutic intervention:
therapist-administered sessions of prescribed exercises or physical
techniques, with per-session completion metrics, difficulty/assistance
levels, and scheduled treatment-plan adherence — closer to a course of
medication "delivered" over weeks than to a one-off encounter.

## How the leader implements it

Marley ships a full rehab/physiotherapy sub-module: Exercise Types
(with body-part mapping and instructional media), Therapy Types and
Therapy Plans (prescribed course: N sessions of these types), Therapy
Sessions (each with target-vs-completed counts and assistance level),
and configurable Patient Assessment Templates to measure progress.
Physio-specific vocabulary flows through scheduling and billing
cleanly.

## Where the other system stands

OpenEMR documents group therapy encounters as visit notes, but has no
structured model of exercise prescriptions, per-session metric
tracking, or plan-adherence views. A PT practice on OpenEMR uses
generic forms and loses the therapy-plan structure.

## Implication for openChart

This is Marley's proof that a focused specialty module can beat the
generalist incumbents' clinical depth, and it validates an openChart
strategy (Synthesis Theme 4): choose one launch-relevant specialty and
out-model the generic products. The shapes here — plan, session, per-
session metrics against plan schedule — generalize beyond physio
(dental treatment courses, nutrition plans, lab-test series), so
"course-of-therapy" may deserve to be an openChart *primitive*
rather than a physio-only module.

## Build / adopt options

- Adopt the plan/session/metrics pattern as a reusable openChart
  primitive.
- Decide launch specialty: physio is validated by Marley's effort;
  nutrition/lab-series may fit PR clinic demographics better.
- Defer therapist-specific media libraries (instructional video) to
  post-v1 unless physio is the launch specialty.

## Verification links

- Marley docs (exercise types, therapy plan): https://marley.health
- Marley repo: https://github.com/earthians/marley
