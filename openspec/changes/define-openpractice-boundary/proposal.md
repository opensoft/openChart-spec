code_surface: openChart (the open_chart Frappe application in opensoft/openChart-code). In scope: a configured openChart issuer; validation against openPractice's canonical schemas, pinned by digest; `OC Patient External Identifier` rows in namespace `openpractice`; a dedicated integration role narrower than System Manager; link, review, revocation, demographic-update and correction-request handling under `openpractice-ehr-patient-link/1.0`; a namespace-aware identity decision; an immutable store of applied administrative demographic versions, projected onto `OC Patient`; a link-level suspension on date-of-birth changes; honoring confidential-communication instructions in every patient communication openChart or a system it drives originates (PL-16); durable outbound delivery; and a publication surface for `openpractice-ehr-clinical-facts` with initial admission at `1.0` and an explicitly admitted migration to `2.0`. Out of scope: billing, claims, receivables, accounting, coverage or guarantor data, appointment operations (openPractice owns the administrative appointment under ruling 31; appointment events are a later MINOR version), and any change to the ratified `expanded-patient-intake` requirements.
target_release: openPractice boundary v1. The change archives when a landed, validator-green open_chart revision meets three conditions: it passes contract tests for both contracts against an openPractice double at the recorded schema digests; it still passes the standalone golden-intake round trip with no openPractice installed; and it reports no billable facts until a governed clinical-encounter capability exists.
Status: ratified
Ratified by: Brett Heap on 2026-12-12 at 23:37:19 UTC. See the owner decision and companion verification below.

## Why

openPractice is defining its MVP boundary with the EHR. Each system owns its own patient record, and the two records are linked. openPractice is the source of administrative demographics. Clinical facts for charge capture come from the EHR through versioned FHIR R4-compatible contracts.

openChart is the first EHR on the other side of that boundary. Its ratified `expanded-patient-intake` capability already provides:
- `OC Patient` as the local anchor;
- namespaced, versioned `OC Patient External Identifier` records;
- an identity-review state instead of merging;
- a versioned, authorized API;
- the rule that openChart operates without openPractice.

This change specifies openChart's half of both contracts. It uses the contract identifiers, versions, namespaces and issuer rules of the openPractice change, and validates against openPractice's canonical schemas, pinned by digest.

## What Changes

- **Link identity.** openChart configures a stable issuer and identifies its patients as (openChart issuer, `openchart`, `OC Patient` identifier). It stores openPractice's reference as (openPractice issuer, `openpractice`, value) in an `OC Patient External Identifier` row. Every message carries a `link_id`, and version counters are tracked per link. `OC Patient` stays the clinical anchor.
- **Canonical schemas.** openChart admits each wire version and its pinned SHA-256 schema digest for the authenticated peer and contract, starting with exact version `1.0` only (PL-04 and PL-12).
- **Link requests.** openChart accepts link requests only from a dedicated integration role, narrower than System Manager, that is named in planning. `link_existing` requests are checked deterministically against the built DocType: the projected name is normalized and compared, the date of birth must be equal, and an empty date of birth goes to review.
- **Identity review.** Conflicts go to identity review with a single resolver. Revocation wins. A second active `openpractice` link on one patient can never resolve as `confirmed`. Nothing is ever merged.
- **Demographic updates.** openChart applies them only on an active link. It acknowledges each update with one of `applied`, `duplicate`, `stale`, `rejected` or `identity_review`, and stores every applied version immutably. It projects the legal name and date of birth onto `OC Patient`, never overwrites `sex_recorded`, and never alters clinical or patient-reported content.
- **Date-of-birth changes.** A change to the date of birth suspends the link. Later versions are held. A current authorized confirmation applies only the held snapshot the reviewer compared and reports its version. Later snapshots follow normal processing. Rejection sends `demographics.hold_rejected`.
- **Local edits.** Direct edits to the projected fields of a patient with an established link, one that has been active at least once, are refused, whether made by staff or by intake flows such as HealthLinc. They are routed to openPractice as `demographics.correction_requested` through that link. Intake submissions are still accepted. A link in identity review since its request has never been confirmed as the same person: it refuses no edit, carries no correction request, applies and projects nothing, and gives no communication instructions (⚑ design calls 1 and 2).
- **Revocations.** openChart accepts and sends `link.revoked`.
- **Outbound delivery and diagnostics.** Every outbound contract message uses a durable delivery mechanism, not site-local realtime events. Diagnostics carry no PHI.
- **Clinical facts.** openChart publishes billing-relevant facts with a capability result. Until a clinical-encounter capability exists, the capability result reports no billable facts. Patient-reported statements are never published as diagnoses. openChart owns no billing or accounting, and it still operates without openPractice.

## Capabilities

### New Capabilities

- `openpractice-patient-linkage` (PL-01 to PL-16): openChart's side of `openpractice-ehr-patient-link/1.0`.
- `openpractice-clinical-fact-publication` (CF-01 to CF-06): openChart's side of the versioned `openpractice-ehr-clinical-facts` contract.

### Modified Capabilities

None. The ratified `expanded-patient-intake` requirements are cited and left unchanged.

## Impact

- **openChart:** issuer configuration; schema validation pinned by digest; versioned commands; a dedicated role; an extended identity decision; a demographic version store and projection; refusal of edits to projected fields for patients with an established link; durable outbound delivery; and a publication surface.
- **Dependencies:** openPractice is a consumer, never a prerequisite. Billable publication depends on a future openChart clinical-encounter capability.
- **Governance:** openChart's constitution is still the unfilled template. A Constitution Check, and with it the plan phase, needs a constitution adopted through separate governance first.
- **Safety:** synthetic fixtures only, no PHI in diagnostics, no clinical or autonomous authority, and no billing data.
- **Cross-reference:** companion change `opensoft/openPractice-spec` `define-mvp-practice-foundation` (EB-01 to EB-20), with identical contract identifiers, admitted exact wire versions, namespaces, issuer rules and schema digests.

## Owner decision and companion verification

Brett Heap recorded unconditional ratification on 2026-12-12 at 23:37:19 UTC. The owner selected the ordered multi-feature handoff (A) and expressly adopted the complete openPractice owner statement. The technical record transcribes that decision. Each feature retains its own prerequisites. This decision authorizes no runtime activation, peer admission or data migration.

The approved inputs below identify the exact artifacts before the ratification stamps and evidence were added.

| Change | Repository revision | Change tree |
| --- | --- | --- |
| `define-mvp-practice-foundation` | `opensoft/openPractice-spec@8af7ede49fd2360e06f77b43fd52ec71b9b8b88e` | `2340003440f32c76fc68998cdc672ba68e92cfdf` |
| `define-openpractice-boundary` | `opensoft/openChart-spec@cbe03137ebe23dbbe6073714fd392b0d09a6e2ab` | `5d479e6ed613a7cd32aef115654e63b8569b7f17` |

OpenSpec 1.3.1 ran both strict checks from 2026-12-12T23:35:21Z through 2026-12-12T23:35:26Z.

| Command | Exit | Output |
| --- | --- | --- |
| `openspec validate define-openpractice-boundary --strict --no-interactive` | 0 | Change 'define-openpractice-boundary' is valid |
| `openspec validate define-mvp-practice-foundation --strict --no-interactive` | 0 | Change 'define-mvp-practice-foundation' is valid |

All four files in the openPractice `contracts/SHA256SUMS` manifest matched their recorded SHA-256 values. PL-04 and EB-10 agree on the following three EHR entries.

| Contract and version | openPractice SHA-256 | openChart PL-04 SHA-256 |
| --- | --- | --- |
| `openpractice-ehr-patient-link/1.0` | `82d87592de7101a5aa0ac4a4c926a4c5ebced906f48508ca4961685905f600a3` | `82d87592de7101a5aa0ac4a4c926a4c5ebced906f48508ca4961685905f600a3` |
| `openpractice-ehr-clinical-facts/1.0` | `9ae9648bd803f3bae6ee04fc0123409b741b8466a9a013f19d4dd91def07900d` | `9ae9648bd803f3bae6ee04fc0123409b741b8466a9a013f19d4dd91def07900d` |
| `openpractice-ehr-clinical-facts/2.0` | `716d24015cb1a25455241f54681435ee1b79bad0bc028c3438e1710b4317da73` | `716d24015cb1a25455241f54681435ee1b79bad0bc028c3438e1710b4317da73` |

Both contracts start at 1.0. Clinical-facts 2.0 needs separate bilateral admission and authenticated digest binding. Patient-link stays at 1.0. EB-02 and PL-03 require stable unique configured issuers independent of host paths. Both compare the full issuer, namespace and value triple. openPractice stores `openchart` and openChart stores `openpractice`. The ruling 93 EHR items from openPractice-spec PR #116 landed in `fb20b275914042b5485051f27b32acd5a8a27aff`, an ancestor of the approved openPractice revision.

### Five approved decisions

These decisions settle the proposed calls in the openChart design and the corresponding EB-08 and EB-09 rules. The proposal labels in the reviewed design describe their state before this ratification.

1. Distinguish a previously established link under review from one that has never been confirmed. The latter cannot change the patient record or receive that patient's corrections.
2. Use neither restrictions nor alternate contact details from a link that has never been confirmed.
3. At first confirmation apply only the snapshot actually compared and report its version. Under EB-08 (F-24), a valid current confirmation triggers republication of newer data when the applied version is missing or behind. Existing holds still apply.
4. Revocation and supersession are terminal. Cancel pending holds, discard stale resolutions and require a new link identifier to reconnect.
5. Under EB-09 (F-22), acknowledge receipt without deciding a correction while identity review is open. If the link ends, close the request unapplied without sending a resolution. Keep the correction visible and submit a new request only through a newly established link to the same issuer.

## Test 14 amendment approved for isolated synthetic use on 2026-12-18

Brett is accountable for both applications. Use one practice issuer, dedicated
OC Patient Link Integration credentials, explicit office and subject authorization,
a named staff confirmation and no autonomous linking. Replay the same durable
decision by both IDs after a lost reply. A definitive stale revision must prove
no write and require fresh comparison. Ambiguous outcomes stay pending.
The contract for patient-link 1.0 remains unchanged. Multi-issuer projection,
live routes and broader clinical acts are outside the approval.

Use the separately admitted openpractice-ehr-documentation-status 1.0 response
bound to an authenticated request nonce, tenant, both issuers, link, patient and
encounter. The exact response schema SHA-256 is 173ae7bdb56fca3a15e9a6bf4f5807417e8071158ac8ec0ef00301d2ac1cbe6d.
No clinical content belongs in this response. Only explicit unsigned evidence
shows the waiting message and filing countdown. Missing or inaccessible evidence
holds billing neutrally. Withdrawal review prevails. No status authorizes a draft.
Keep clinical-facts 1.0 and 2.0 unchanged. Use the clinical source in
openChart-spec fbba5a3f2996841aab947026cd19876b26776534 and retain CF-06 outside that scope.
