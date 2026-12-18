## ADDED Requirements

### Requirement: CF-01 openChart publishes billing-relevant clinical facts through the versioned contract
openChart SHALL publish the clinical facts that openPractice needs for charge capture under `openpractice-ehr-clinical-facts` at the exact version and schema digest admitted for that peer (PL-04 and PL-12), initially `1.0`. Publication has three parts:
- **Pointer-only notifications** (`encounter.documentation_final`, `clinical_fact.corrected`, `clinical_fact.entered_in_error`). These carry resource references and no clinical content.
- **A `capability.result`** stating whether openChart supports billable facts.
- **Authenticated FHIR R4-compatible `facts.result` reads**, containing:
  - Encounter: identifier, status, type, period, location and participating practitioners;
  - encounter-diagnosis Condition: coding, rank and encounter reference, for `confirmed` diagnoses only (ruling 87);
  - Procedure: coding, quantity where documented, performed time, performer and encounter reference;
  - a documentation-final indicator with signer reference and signed time.

Codings SHALL carry a code system and a code only, never descriptor text. Publication SHALL be limited to patients with an `active` `openpractice` link, and to integration identities authorized for the billing purpose. The one exception is ruling 88. After a link ends `revoked` or `superseded`, openChart SHALL still deliver pointer-only retractions of facts it already published under that link (CF-04). It SHALL publish no new fact and serve no read under that link. A later active link for the same patient is governed by this requirement as usual. This is consistent with `define-clinical-acts-foundation` and its tension CT-15.

#### Scenario: Documentation becomes final
- **WHEN** a clinician finalizes an encounter for a linked patient, once a clinical-encounter capability exists
- **THEN** openChart sends a pointer-only notification, and an authorized read returns the encounter, diagnoses, procedures and documentation-final indicator

#### Scenario: Patient not linked
- **WHEN** an encounter is finalized for a patient with no active `openpractice` identifier
- **THEN** openChart sends no notification and serves no read for that patient

#### Scenario: A retraction after the link is revoked
- **WHEN** a fact published under a link is retracted after that link is revoked
- **THEN** openChart delivers the pointer-only retraction, and publishes nothing new and serves no read under that link (ruling 88)

#### Scenario: Failure: an unconfirmed diagnosis
- **WHEN** a finalized encounter carries a diagnosis that is not `confirmed`
- **THEN** openChart does not publish that diagnosis (ruling 87)

### Requirement: CF-02 Only clinician-authored final documentation is published as billable
openChart SHALL mark a fact billable only when it comes from clinician-authored documentation that is final and signed. Patient-reported statements MUST NOT be published as diagnoses or procedures. This covers `OC Condition Statement` and every other intake family, consistent with the ratified rule that intake confers no clinician or autonomous authority.

#### Scenario: Patient-reported condition
- **WHEN** a linked patient's accepted intake includes a patient-reported condition
- **THEN** no encounter diagnosis is published from it

### Requirement: CF-03 Publication is minimum necessary and never by database access
Reads SHALL return only the fields the canonical schema defines. openChart MUST NOT expose note text, medication lists, results or orders through this contract. It SHALL serve the contract only through its versioned API, and MUST NOT give openPractice database or table access, even when both share a Frappe site.

#### Scenario: A consumer asks for note text
- **WHEN** a read asks for an encounter's note text
- **THEN** openChart returns only the schema's fields

### Requirement: CF-04 Corrections and retractions are published as new versions
openChart SHALL publish a corrected fact as a new version that references the version it supersedes. It MUST NOT silently overwrite a published fact. A retraction SHALL be a pointer-only `clinical_fact.entered_in_error` notification under the schema pinned in PL-04, with an explicit `retraction_reason` under ruling 89:

- `entered_in_error` applies to exactly one published Condition or Procedure that was itself marked entered in error while its encounter stays published. Put that pointer in `resource_refs` and send no pointers in `supersedes`.
- `withdrawn` applies to every other retraction. This includes a diagnosis refuted or otherwise no longer `confirmed` under ruling 87, a diagnosis moved to the problem list, a coding the canonical schema cannot hold, a correction delivered as a retraction after its link ends, and every retraction that names an Encounter along with the facts withdrawn with it.

For admitted versions `1.0` and `2.0`, openChart SHALL put every retraction target in `resource_refs`, send no pointers in `supersedes`, and always send one of the two defined codes and MUST NOT send a code or any additional field or content that states a withdrawal's cause. An Encounter-level retraction always carries `withdrawn`. Both pinned schemas allow an absent reason or a well-formed undefined reason in the existing field. Only the pinned `1.0` schema admits a legacy retraction with a nonempty `supersedes`; EB-15 governs the effect of those legacy pointers. EB-15 requires openPractice to apply either as `withdrawn` on an otherwise valid admitted message. This handling does not admit another wire version or undeclared fields. openChart MUST NOT put `retraction_reason` on any other message. A later governed version may define another code only after its exact version and digest are admitted for the peer under PL-04 and PL-12.

A retry SHALL reuse the original serialized retraction, wire version, digest and `message_id` through PL-14 so openPractice can authorize it and apply the retraction once under EB-15. A read can already be in flight when a retraction is sent. The two paths follow the exact-version billing guard in EB-15.

After a link ends `revoked` or `superseded`, openChart SHALL still deliver pointer-only retractions of facts it already published under that link. It SHALL publish no new fact and serve no read on the ended link (ruling 88 and CF-01).

#### Scenario: A diagnosis is corrected after publication
- **WHEN** a clinician corrects a published diagnosis
- **THEN** openChart sends `clinical_fact.corrected`, and the read returns the new version with a reference to the superseded one

#### Scenario: A published diagnosis is refuted
- **WHEN** a clinician amends a published diagnosis so that it is no longer `confirmed`
- **THEN** openChart sends `clinical_fact.entered_in_error` with `retraction_reason` `withdrawn` and no additional cause, and no later read returns the diagnosis as billable (ruling 87)

#### Scenario: One published procedure is entered in error

- **WHEN** a clinician marks one published Procedure entered in error while its Encounter stays published
- **THEN** openChart sends `clinical_fact.entered_in_error` with exactly that Procedure's pointer and `retraction_reason` `entered_in_error`

#### Scenario: An encounter is withdrawn with its facts

- **WHEN** openChart retracts an Encounter and its published Conditions and Procedures
- **THEN** openChart sends the affected pointers with `retraction_reason` `withdrawn` and no additional cause, regardless of why it withdrew them

#### Scenario: A correction is delivered as a retraction after a link ends

- **WHEN** openChart corrects a fact it published under a link that has since been revoked or superseded, and the correction is delivered as a retraction
- **THEN** openChart sends only the original fact pointer on that link with `retraction_reason` `withdrawn` and serves no read or new fact under the ended link

### Requirement: CF-05 openChart owns no billing or accounting
openChart SHALL NOT create or store charges, claims, receivables, payments, refunds or accounting postings. It SHALL NOT produce FHIR billing resources such as ChargeItem or Claim, and SHALL NOT integrate with any accounting system. It SHALL NOT request or store guarantor, coverage or financial data from openPractice under either admitted contract.

#### Scenario: A billing feature is proposed for openChart
- **WHEN** a plan proposes generating charges or accounting entries in openChart
- **THEN** the plan is out of scope for openChart; that work belongs to openPractice

### Requirement: CF-06 Until a clinical-encounter capability exists, openChart reports no billable facts
Until a separately governed openChart capability records clinician-authored encounters, diagnoses and procedures, openChart SHALL report `billable_facts_supported: false` in its `capability.result`. Every `facts.result` read SHALL return `no_billable_facts`, and openChart SHALL NOT substitute patient-reported statements. While this holds, openPractice may enter charges for linked patients manually, marked as manual.

#### Scenario: openPractice asks before encounters exist
- **WHEN** openPractice reads the capability and facts for a linked patient before the clinical-encounter capability exists
- **THEN** the capability result is false, facts reads return `no_billable_facts`, and nothing is published from intake statements

### Requirement: Status-only documentation response for the isolated handoff
The system SHALL use an independently pinned status response and SHALL retain a billing hold until matching final evidence is available.

#### Scenario: Explicit unsigned status
- **WHEN** a mapped encounter has an authorized clinician start and no signature
- **THEN** the practice displays the waiting message with the filing clock and creates no draft

#### Scenario: Unconfirmed status
- **WHEN** an exact authorized response is unavailable
- **THEN** the practice cannot infer an unsigned state or create a draft
