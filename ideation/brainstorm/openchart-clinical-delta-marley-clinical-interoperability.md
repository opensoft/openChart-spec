Status: brainstorm
Topics: openchart-clinical-delta-marley
Date: 2026-11-27

# Delta C3 — Clinical Interoperability: CCDA, SMART on FHIR, Direct (OpenEMR's Lead)

## What the capability is

Standardized clinical data exchange in three shapes: C-CDA document
export/import (the continuity-of-care record format the US legalized),
SMART on FHIR API conformance (US Core profiles, app-launch OAuth) for
the modern app ecosystem, and Direct secure messaging (the provider-to-
provider email-grade transport used for referrals and HIE).

## How the leader implements it

OpenEMR is ONC-certified on all three: C-CDA generation/consumption,
a claimed SMART on FHIR US Core implementation with patient/provider
launch contexts, and Direct Messaging built in. Certification makes
these trajectory-set for any EHR operating with US payers.

## Where the other system stands

Marley is described as FHIR-influenced in design, but ships no
conformance-tested FHIR server surface, no C-CDA document layer, and
no Direct messaging. "FHIR-influenced" does not mean interoperable.

## Implication for openChart

The biggest structural decision (Synthesis Theme 1): model openChart's
core clinical data as FHIR resources internally so interoperability is
structural, not a bolt-on; or model natively and write a FHIR adapter.
The middle ground (FHIR-shaped but unverified, Marley's pattern)
is the worst of both. C-CDA/Direct arrive only with the certification
umbrella (A9 in openPractice); FHIR conformance alone can serve PR /
private-pay networks without ONC.

## Build / adopt options

- Recommended: FHIR resources as internal model; validate with the
  public HL7 tooling from day one (cheap insurance).
- Defer C-CDA and Direct entirely until the certification epic.
- Do not market "FHIR-based" without conformance testing — the Marley
  pattern is a cautionary example, not a template.

## Verification links

- OpenEMR ONC certification: https://open-emr.org/wiki/certification
- HL7 FHIR US Core implementation guides: https://hl7.org/fhir/us/core
