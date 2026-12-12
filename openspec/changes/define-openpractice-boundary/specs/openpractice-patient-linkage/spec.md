## ADDED Requirements

### Requirement: PL-01 OC Patient remains the clinical patient anchor
openChart SHALL keep `OC Patient` as the anchor of every clinical record for a patient linked to openPractice. A link MUST NOT replace the openChart patient identifier, MUST NOT merge patients, and MUST NOT transfer ownership of any clinical record to openPractice. This requirement adds to the ratified `expanded-patient-intake` rule that an external identifier must not replace the openChart patient identifier or silently merge patients. It does not modify that rule.

#### Scenario: A patient is linked
- **WHEN** an openPractice link is created for an existing `OC Patient`
- **THEN** the `OC Patient` identifier is unchanged and every clinical record still references it

### Requirement: PL-02 The openPractice reference is a namespaced external identifier
openChart SHALL store each openPractice link as an `OC Patient External Identifier` row with these fields:
- `namespace` set to `openpractice`;
- `issuer_or_endpoint` set to the openPractice deployment's issuer;
- `value` set to the openPractice patient identifier;
- `status` set to one of `active`, `superseded`, `revoked` or `identity_review`;
- an effective interval and an `identifier_version`;
- provenance naming the exact admitted contract version, initially `openpractice-ehr-patient-link/1.0`, the `link_id`, and the message that created or changed the row.

A revoked or superseded row SHALL remain stored with its status and effective end. `revoked` and `superseded` are terminal: no transition SHALL take a link out of either, so a link that is revoked or superseded never becomes `active` or `identity_review` again (⚑ design call 4 in `design.md`). A `link.request` that names a `link_id` already revoked or superseded SHALL be answered `refused`, with reason `link_revoked` or `link_superseded`.

A link is **established** from the moment it first becomes `active`: when openChart answers `linked` to its `link.request` (PL-05), or when a review of it resolves `confirmed` (PL-06). It stays established until it is revoked or superseded, including while a date-of-birth hold puts it in `identity_review` (PL-08). A link that has been in `identity_review` since its request, because the agree check failed (PL-05) or a conflict was found (PL-06), has never been established: nothing has confirmed that its openPractice patient and the `OC Patient` are the same person. openChart SHALL record, for each `openpractice` row, whether the link has been established. Planning decides how (⚑ design call 1 in `design.md`). Only an established link carries edit refusals, correction requests, applied demographics or confidential-communication instructions (PL-07 to PL-10, PL-16).

#### Scenario: A link is stored
- **WHEN** openChart links an `OC Patient` to an openPractice patient
- **THEN** a row exists with namespace `openpractice`, the openPractice issuer and identifier, status `active`, and provenance naming the contract, `link_id` and message

### Requirement: PL-03 openChart has a configured issuer and compares references as triples
openChart SHALL have a configured, stable issuer identifier that is unique across deployments and is never derived from a host path. openChart SHALL identify its patients to openPractice as (openChart issuer, `openchart`, `OC Patient` identifier). It SHALL compare `openpractice` references as (issuer, namespace, value) triples, never by value alone.

#### Scenario: Two openChart sites
- **WHEN** two openChart deployments both have `OC-PAT-00001` and link to the same openPractice deployment
- **THEN** each identifies its patient with its own issuer, and openPractice holds two distinct links

### Requirement: PL-04 openChart admits exact contract versions and verifies their canonical schema digests
For each authenticated peer, openChart SHALL configure the supported contract names, exact wire versions and corresponding SHA-256 schema digests that both sides admit. Version `1.0` is initially the sole admitted version of each contract. The canonical schemas are owned by `opensoft/openPractice-spec` change `define-mvp-practice-foundation`:
- `openspec/changes/define-mvp-practice-foundation/contracts/openpractice-ehr-patient-link-1.0.schema.json`, SHA-256 `82d87592de7101a5aa0ac4a4c926a4c5ebced906f48508ca4961685905f600a3`
- `openspec/changes/define-mvp-practice-foundation/contracts/openpractice-ehr-clinical-facts-1.0.schema.json`, SHA-256 `9ae9648bd803f3bae6ee04fc0123409b741b8466a9a013f19d4dd91def07900d`
- `openspec/changes/define-mvp-practice-foundation/contracts/openpractice-ehr-clinical-facts-2.0.schema.json`, SHA-256 `716d24015cb1a25455241f54681435ee1b79bad0bc028c3438e1710b4317da73`

openChart SHALL send only an exact version admitted for the destination peer and contract, and validate every outbound message against the pinned schema before delivery. Except during the explicitly agreed predecessor transition in EB-10, every exchange SHALL bind the actual verified schema digest and wire version to the authenticated sender and receiver using authenticated transport metadata or authenticated negotiation under EB-10. For a read exchange the response SHALL match the request's admitted binding as well. On receipt, openChart SHALL verify that selection against its per-peer admission and canonical schema bytes, and validate the full message before application processing or payload persistence. It SHALL refuse a version or digest without a matching admission (PL-12). The digest identifies the schema even after archival moves the file. A new version or pin is usable only after both changes record the same version and digest and both peers have admitted the pair.

#### Scenario: A received message fails the schema
- **WHEN** openChart receives a message that fails validation against the schema pinned for the authenticated peer and exact version, including an undeclared envelope or payload field
- **THEN** it answers `rejected` with reason `schema_invalid`, changes no application state, and retains no unvalidated payload

#### Scenario: The version is admitted for another issuer
- **WHEN** an otherwise valid `1.0` message uses a contract version admitted for a different peer issuer but without a matching version and digest admitted for its authenticated issuer
- **THEN** openChart rejects it with `schema_invalid` and makes no application change

### Requirement: PL-05 Link requests come only from a dedicated integration role and are checked deterministically
openChart SHALL accept `link.request` messages only from an authenticated integration identity that holds a dedicated openChart integration role. The role SHALL be narrower than `System Manager`, and its name and permissions SHALL be fixed in planning. It SHALL be authorized for subject, tenant, purpose and role, as the ratified API requirement demands. openChart SHALL answer each request with exactly one `link.result`: `linked`, `identity_review` or `refused`.

- **`create_new`.** openChart SHALL create an `OC Patient` from the snapshot and link it.
- **`link_existing`.** openChart SHALL link the named `OC Patient` only when both of these hold:
  - the snapshot's legal name, projected as the canonical schema defines, equals `OC Patient.patient_name`, after both are normalized (Unicode NFKC, case folding, trimming, and collapsing internal whitespace to one space);
  - the snapshot's date of birth equals `OC Patient.date_of_birth`.

  A difference in either SHALL place the link in `identity_review`, as SHALL an empty `OC Patient.date_of_birth`.

openChart MUST NOT create a link from its own matching.

#### Scenario: Names agree after normalization
- **WHEN** the snapshot's projected name is `Ana  María Example` and `OC Patient.patient_name` is `ana maría example`, and the dates of birth are equal
- **THEN** openChart links the patient and answers `linked`

#### Scenario: openChart's record has no date of birth
- **WHEN** a `link_existing` request names an `OC Patient` whose `date_of_birth` is empty
- **THEN** the link enters `identity_review` with reason `date_of_birth_empty`

#### Scenario: Unauthorized caller
- **WHEN** a caller without the integration role sends a link request
- **THEN** openChart answers `refused` and stores nothing

### Requirement: PL-06 Linkage conflicts enter identity review with a single resolver
openChart SHALL place a link in `identity_review` in either of these cases:
- the openPractice issuer and value are already `active` on another `OC Patient`;
- the target `OC Patient` already holds an `active` `openpractice` identifier from the same issuer with a different value.

The side that raised a review SHALL be its only resolver. Only a decision of the authorized resolver for the current open review may resolve it. openChart SHALL check the `review_id`, `link_id` and issuer-qualified subject against the review and link, authorize the resolver and re-check the current review and link status when the resolution commits. For reviews it raises, openChart SHALL record the outcome (`confirmed` or `revoked`) with actor, time and reason, and send `link.review_resolved`. A review of the second kind SHALL NOT resolve as `confirmed`. A `link.revoked` for the same `link_id` from either side SHALL win over any confirmation. A late, replayed or mismatched confirmation SHALL NOT reopen or resolve a review, apply a snapshot, or queue another confirmation or demographic publication. A revoked or superseded link SHALL stay terminal (PL-02), and an unsent confirmation that has become stale SHALL be withheld (PL-14). Ordinary demographic updates SHALL remain unapplied while a link is in review. Resolution MUST NOT merge, overwrite or delete records. Version counters SHALL be tracked per `link_id`.

**Confirming a link that has never been established (⚑ design call 3 in `design.md`).** This covers a review openChart raised under PL-05 or under this requirement's first case. When its reviewer confirms such a link, the link SHALL become `active` and established (PL-02) at that moment, and openChart SHALL apply demographic snapshots on it under PL-07 and PL-09 from that moment.
- **No unread snapshot.** openChart SHALL NOT apply a snapshot received before the confirmation unless the reviewer re-read it, side by side with the `OC Patient` they confirmed, as part of the confirmation.
- **The snapshot read at confirmation.** The reviewer compares the `link.request` snapshot or a later received snapshot on the same link with the local `OC Patient`. The review binds the confirmation to the exact snapshot and `demographic_version` the reviewer compared. openChart applies and projects only that snapshot under PL-09 in the same transaction as the confirmation.
- **A later snapshot.** A snapshot that arrived after the one the reviewer read is not applied by the confirmation. openChart handles the next snapshot openPractice publishes on the link, the republication described below, under PL-07 and PL-08: it applies it, or holds it for review where its date of birth differs from the one applied.
- **`applied_version`.** `link.review_resolved` with outcome `confirmed` SHALL carry `applied_version` set to the `demographic_version` of the snapshot applied at confirmation. A version lower than openPractice's current version tells openPractice that its later changes have not been applied.

The contract leaves `applied_version` optional and gives it no meaning beyond the version applied. After accepting a current, matching confirmation from the authorized resolver, openPractice publishes its current snapshot on the active link if `applied_version` is older or absent, using `republish_after_review` (`define-mvp-practice-foundation` EB-08, design call F-24). A previously rejected date-of-birth hold continues to suspend publication until correction or re-assertion. openChart handles a republication as an ordinary update under PL-07 and PL-08, including a new hold where the republished date of birth differs from the one applied.

#### Scenario: Two openPractice records claim one patient
- **WHEN** a link request targets an `OC Patient` that already holds an active `openpractice` identifier from the same issuer with a different value
- **THEN** the new link enters review, openChart resolves it, it cannot resolve as `confirmed`, and nothing merges

#### Scenario: Revocation crosses confirmation
- **WHEN** openPractice revokes a link while an openChart reviewer is confirming it
- **THEN** the link ends `revoked`

#### Scenario: A confirmation no longer matches the current review
- **WHEN** a confirmation names a review that was already resolved or superseded by a new review, names a different link or subject, arrives from a side that did not raise the current review, or arrives after revocation or supersession
- **THEN** openChart changes no application state, applies no snapshot, and queues neither a fresh confirmation nor a demographic publication

#### Scenario: A link that was never established is confirmed
- **WHEN** a `link_existing` request carrying version 2 failed the agree check, version 3 arrived on the link during the review and was answered `identity_review`, and the reviewer confirms after reading version 3 side by side with the `OC Patient`
- **THEN** the link becomes `active` and established, openChart applies and projects version 3, and `link.review_resolved` carries `applied_version` 3

#### Scenario: A snapshot arrives after the reviewer read the last one
- **WHEN** the reviewer read version 3, version 4 arrives on the link before the reviewer confirms, and the reviewer then confirms
- **THEN** openChart applies version 3 only, `link.review_resolved` carries `applied_version` 3, version 4 is not applied, and openChart handles the next snapshot openPractice publishes on the link under PL-07 and PL-08

### Requirement: PL-07 Administrative demographic updates apply only on an active link through the contract
openChart SHALL accept administrative demographic changes for linked patients only as `demographics.updated` messages on an `active` link. It SHALL compare each message's version with the last version applied on that `link_id`, and answer with exactly one result:

| Result | When |
|---|---|
| `applied` | The version is greater than the last applied version, the link is active, and PL-08 does not require a hold. |
| `duplicate` | The `message_id` was already applied, or the same version arrives with an identical `snapshot` under a new `message_id`, whatever its provenance, because a republication carries a different `provenance.reason` (`define-mvp-practice-foundation` EB-07, design call F-24, PROPOSED there). |
| `stale` | The version is lower than the last applied version. Nothing changes. |
| `rejected` | Version or schema admission fails under PL-04 and PL-12, the same version arrives with a different `snapshot`, or the link is revoked, superseded or unknown. |
| `identity_review` | The link is in review, or the update is held. On a link that has never been established (PL-02), the update is neither applied nor held. |

Each applied version SHALL be stored as an immutable record with the `message_id`, issuer, actor reference, source and coded reason. Prior values SHALL remain retrievable.

An update on a link that has never been established (PL-02) SHALL be answered `identity_review`, with the `review_id` of the link's review. It SHALL NOT be applied, held under PL-08 or projected (PL-09), and nothing in it SHALL direct a communication (PL-16). openChart keeps it only as a received message, which the link's reviewer may compare with the `OC Patient`.

#### Scenario: Out of order
- **WHEN** version 4 arrives after version 5 was applied on the same link
- **THEN** openChart answers `stale` and keeps version 5

#### Scenario: Republish
- **WHEN** an already-applied version arrives again with an identical `snapshot` under a new `message_id`, carrying reason `republish_after_review`
- **THEN** openChart answers `duplicate`

#### Scenario: An update on a link that was never confirmed
- **WHEN** a `demographics.updated` message arrives on a link that has been in `identity_review` since its request and has never been `active`
- **THEN** openChart answers `identity_review` with the link's `review_id`, applies and projects nothing, starts no hold, and takes no communication instruction from the snapshot

### Requirement: PL-08 A date-of-birth change suspends demographic application on the link
When an incoming snapshot's date of birth differs from the date of birth openChart has currently applied for that link, openChart SHALL hold the update. It SHALL set the link's identifier status to `identity_review` and answer `identity_review` with a `review_id`. While the hold is open, every later version on that link SHALL also be held, unapplied. openChart is the resolver.

- **On confirmation**, openChart SHALL apply only the held snapshot the authorized reviewer compared in the current matching review (PL-06), set the status to `active`, and send `link.review_resolved` with outcome `confirmed` and that snapshot's `applied_version`. Newer unseen snapshots SHALL remain unapplied by that confirmation. Any later republication is handled under PL-07 and PL-08.
- **On rejection**, openChart SHALL apply none of the held versions, set the status back to `active`, and send `demographics.hold_rejected` listing the held versions.

Resolving a hold, by confirmation or rejection, SHALL re-check the current `review_id`, resolver authority and link status at commit (PL-06). A stale or replayed resolution applies nothing and queues nothing. Neither outcome SHALL change a link that is revoked or superseded (PL-02). Such a link has no open hold, and the reviewer's resolution applies nothing and sends nothing. When a link is revoked or superseded, every open hold on it SHALL be cancelled at that moment, with the reason recorded: the revocation or supersession that ended the link. openChart then applies none of the held versions, and sends neither `link.review_resolved` nor `demographics.hold_rejected` for the hold (⚑ design call 4 in `design.md`).

A later snapshot whose date of birth still differs from the applied value SHALL start a new hold.

A hold arises only on an established link (PL-02), which has a date of birth applied. On a link that has never been established, an update is answered under PL-07 and starts no hold.

#### Scenario: Two held versions are confirmed
- **WHEN** version 5 changes the date of birth, version 6 arrives during review, and the authorized reviewer compares version 6 before confirming the current review
- **THEN** openChart applies version 6, the link becomes `active`, and `link.review_resolved` reports `applied_version` 6

#### Scenario: A newer held snapshot arrives after the reviewer reads version 5
- **WHEN** a reviewer compares held version 5, version 6 arrives unseen before the same review is confirmed, and version 6 is later republished
- **THEN** openChart initially applies only version 5 and reports `applied_version` 5, retains any restrictions already honored from held version 6 (PL-16), and handles the republished version under PL-07 and PL-08 without skipping a required date-of-birth hold

#### Scenario: A full snapshot cannot bypass the hold
- **WHEN** a hold is open for version 5 and version 6 carries the same new date of birth plus an address change
- **THEN** version 6 is held too, and nothing is applied until the review resolves

#### Scenario: The change is rejected
- **WHEN** the reviewer rejects a held date-of-birth change
- **THEN** the prior date of birth stays, the link returns to `active`, and openChart sends `demographics.hold_rejected` listing the held versions

#### Scenario: The link is revoked during a hold, and the reviewer then rejects
- **WHEN** a hold is open for version 5, openPractice sends `link.revoked` for the link, and the reviewer then rejects the held change
- **THEN** the hold was cancelled at the revocation, with that reason recorded. The link stays `revoked`, nothing is applied, neither `demographics.hold_rejected` nor `link.review_resolved` is sent, later updates on that `link_id` are answered `rejected`, and no clinical-fact read is served under it (CF-01)

### Requirement: PL-09 Applied name and date of birth are projected onto OC Patient; nothing clinical is overwritten
openChart SHALL project the applied legal name onto `OC Patient.patient_name`, using the canonical schema's projection, and the applied date of birth onto `OC Patient.date_of_birth`. Where a patient has established links from more than one openPractice issuer, this change does not decide which link's applied legal name and date of birth are projected (`design.md` Open Question 4). Every prior value SHALL be kept in the applied-version history. Administrative sex, gender identity, pronouns, preferred language, telecom, addresses and confidential-communication instructions SHALL live in the applied-version record. An administrative update MUST NOT alter intake submissions, patient-reported statements or clinical records, and MUST NOT overwrite `OC Patient.sex_recorded`. Nothing SHALL be projected from a link that has never been established (PL-02). Until the link is confirmed, the patient's `patient_name` and `date_of_birth` stay openChart's own.

#### Scenario: Administrative sex changes
- **WHEN** an applied update changes administrative sex
- **THEN** the applied version records it, `OC Patient.sex_recorded` is unchanged, and no submission or statement changes

### Requirement: PL-10 Direct edits to the projected fields of a patient with an established link are refused and routed to openPractice
For a patient whose `openpractice` link is established (PL-02) and has status `active`, or `identity_review` because of a date-of-birth hold (PL-08), openChart SHALL refuse every direct edit to `OC Patient.patient_name` or `OC Patient.date_of_birth`, whether it comes from openChart staff or from an intake flow such as HealthLinc. openChart SHALL instead send the proposed change to openPractice as a `demographics.correction_requested` message through that link, and record the request. Where the patient has more than one established link, each from a different openPractice issuer (PL-06), openChart SHALL send a separate request through each of them, because each practice decides on its own record (⚑ design call 5 in `design.md`). An intake submission carrying identity data SHALL still be accepted and persisted under the ratified intake requirements. Only the change to the projected fields is withheld and routed. Under contract version 1.0, openChart SHALL NOT send `demographics.updated` messages to openPractice. After the link is revoked or superseded, the refusal no longer applies.

**A link that has never been established.** A link that has been in `identity_review` since its request (PL-05, PL-06) has not been confirmed as the same person, and may name an unrelated openPractice record. openChart SHALL refuse no edit for its sake, and SHALL send no `demographics.correction_requested` through it. The patient's `patient_name` and `date_of_birth` stay openChart's own until the link is confirmed (⚑ design call 1 in `design.md`). An edit made meanwhile changes openChart's record only, under its ordinary rules, as for a patient with no link. Nothing is sent to openPractice, and the link's reviewer compares the records as they stand at resolution. Where the patient also has an established link, the established links govern: the edit is refused and routed as above, and nothing is sent through the link that has never been established.

**What openChart expects back (⚑ design call 5 in `design.md`).** This follows `opensoft/openPractice-spec` `define-mvp-practice-foundation` EB-09, PROPOSED there.
- **`received` means only received.** openPractice answers each correction request with `correction.ack`, whose result is `received`, or `rejected` with a `reject_reason`. It answers `received` even where it holds the link in identity review, including a review it raised on a link that openChart holds `active`. openChart SHALL record a `received` request as open, never as accepted.
- **A `rejected` acknowledgement closes the request, not the correction.** A request answered `rejected` SHALL be closed unapplied, with the `reject_reason` recorded, and its correction SHALL be kept for re-sending as below. An example is `link_revoked`, for a request in flight when its link ended. A `reject_reason` other than `link_revoked`, `link_superseded` or `link_unknown` concerns the message, not the link, so it SHALL also raise an integration exception that holds only the `message_id`, the `link_id` and the code (PL-13). Where the reason concerns the message and the link is still established, the correction is re-sent through that link, as a new request, once the integration exception is resolved (⚑ design call 5 in `design.md`, PROPOSED).
- **Nothing is decided during openPractice's review.** While that review is open, the request is neither accepted nor declined, and no `correction.resolved` arrives. openChart SHALL keep the request open, and SHALL raise no error for the wait.
- **A link that ends closes the request, not the correction.** A request still unresolved when its link ends `revoked` or `superseded` SHALL be treated as closed unapplied. openChart SHALL record that, with the end of the link as the reason. It SHALL raise no error, and SHALL expect no `correction.resolved` for the request: openPractice closes a request unapplied, without telling openChart, whenever its link ends before the request is decided, whether or not a review is open (its EB-09 and design call F-22). A `correction.resolved` that arrives for a request openChart has already closed SHALL be acknowledged with `message.ack` `received`, recorded, and SHALL change nothing.
- **The patient's correction is not lost.** The correction it carried stays open in openChart. openChart SHALL keep it visible on the patient's record, to the staff who handle the patient's demographic corrections, until it is re-sent.
- **Where and what is re-sent.**
  - **Where.** When a link for that patient from the same openPractice issuer as the closed request's link next becomes established (PL-02), openChart SHALL re-send the correction through that link as a new `demographics.correction_requested`, with a new `request_id`. The same issuer is required because the correction was addressed to that practice's record. A link from another issuer is another practice's record, and the correction is not sent to it.
  - **What.** The re-sent request SHALL name only the fields, `legal_name` or `birth_date`, whose proposed value the snapshot applied on that link does not carry, compared as the contract represents them. If that snapshot carries every proposed value, nothing is re-sent and the correction is recorded as met.
  - **Never through an unconfirmed link.** A link that has never been established carries no correction, so nothing is re-sent through one.
- **No contract change.** The patient-link contract gains no reject reason for this case, so PL-04 keeps its pin.

#### Scenario: Staff edit a linked patient's name
- **WHEN** an openChart user edits the name of a patient with an active openPractice link
- **THEN** the edit is refused, a correction request is sent to openPractice, and the name changes only if openPractice applies the correction and publishes a new version

#### Scenario: An intake carries a different date of birth
- **WHEN** a HealthLinc intake for a patient with an active link reports a date of birth that differs from the projected one
- **THEN** the intake submission is accepted and persisted, `OC Patient.date_of_birth` is unchanged, and a correction request is sent to openPractice

#### Scenario: Staff edit during a date-of-birth hold
- **WHEN** an openChart user edits the date of birth of a patient whose link is in `identity_review` because of a date-of-birth hold
- **THEN** the edit is refused and routed to openPractice as a correction request, as it would be on an `active` link

#### Scenario: Staff edit a patient whose link was never confirmed
- **WHEN** a `link_existing` request failed the agree check, its link has been in `identity_review` since the request and has never been `active`, the patient has no other `openpractice` link, and an openChart user edits the patient's date of birth
- **THEN** the edit is made to `OC Patient.date_of_birth` under openChart's ordinary rules, as for a patient with no link, and no `demographics.correction_requested` is sent through that link or to openPractice at all

#### Scenario: A correction through a link that openPractice holds in review
- **WHEN** openChart sends a correction request through a link it holds `active`, openPractice holds that link in a review it raised, and openPractice later resolves the review as `revoked`
- **THEN** openChart records `correction.ack` `received` as received, not accepted, and receives no `correction.resolved`. The revocation closes the request unapplied, with the reason recorded and no error raised, and the refusal of direct edits for that link ends (PL-11). The correction stays visible on the patient's record

#### Scenario: A closed correction is re-sent on the next established link
- **WHEN** a correction request to the legal name and the date of birth was still unresolved when its link was superseded, and a new link for the same patient from the same openPractice issuer later becomes established, with a snapshot that carries the proposed date of birth but not the proposed name
- **THEN** openChart sends a new `demographics.correction_requested` through the new link, with a new `request_id`, naming `legal_name` only. The closed request stays recorded as closed unapplied, and no `correction.resolved` is ever expected for it

#### Scenario: A correction request in flight when its link ends
- **WHEN** openChart sends a correction request, and openPractice answers `correction.ack` `rejected` with `link_revoked` because the link has just been revoked
- **THEN** openChart closes the request unapplied with `link_revoked` recorded, raises no integration exception, and keeps the correction visible for re-sending on the next established link from the same issuer

#### Scenario: A late resolution of a closed request
- **WHEN** a `correction.resolved` arrives for a request openChart closed when its link ended
- **THEN** openChart acknowledges it with `message.ack` `received`, records it, and changes nothing

#### Scenario: A second link in review on a patient with an active link
- **WHEN** a patient has an active link and a second link from the same issuer in `identity_review` under PL-06 that has never been `active`, and an openChart user edits the patient's name
- **THEN** the edit is refused, the correction request is sent through the active link only, and nothing is sent through the second link

### Requirement: PL-11 openChart accepts and sends link revocations
openChart SHALL accept `link.revoked` from openPractice. It SHALL set the identifier row's status to `revoked`, set its effective end, and answer with `message.ack`. openChart MAY send `link.revoked` itself, with a coded reason. Revocation SHALL win over any concurrent or later confirmation or hold resolution of the same `link_id`, and no clinical record SHALL change. A revoked link SHALL never become `active` again (PL-02).

Revocation SHALL also, recording the reason for each (⚑ design calls 4 and 5 in `design.md`):
- cancel every open hold on the link (PL-08);
- close every open correction request that openChart sent through it, unapplied, keeping the correction it carried for re-sending (PL-10).

A `link.review_resolved` with outcome `revoked`, for a review that openPractice raised, SHALL be handled as a `link.revoked` of that link.

#### Scenario: openPractice revokes a link
- **WHEN** openChart receives `link.revoked` for an active link
- **THEN** the row becomes `revoked` with an effective end, openChart acknowledges it, and later updates on that `link_id` are answered `rejected`

### Requirement: PL-12 The boundary contracts use explicitly admitted exact wire versions
openChart SHALL initially admit only version `1.0` of `openpractice-ehr-patient-link` and `openpractice-ehr-clinical-facts`, with the matching SHA-256 digests recorded under PL-04. After peer authentication, openChart SHALL reject a well-formed version with an unsupported MAJOR as `unsupported_major_version`. It SHALL reject a malformed version, an unadmitted MINOR of a supported MAJOR, or a message lacking a matching schema pin as `schema_invalid`. The version checks SHALL precede application processing. Shared MAJOR identifies a compatibility family and grants no admission to a different MINOR. An additive change SHALL use a new MINOR and a separately admitted digest. A breaking change SHALL require a new MAJOR version, a new schema digest recorded in both changes, and a documented migration path.

After owner ratification and paired schema alignment, both peers SHALL stage the authenticated binding upgrade for existing patient-link and clinical-facts `1.0` pairings as described in EB-10. During that explicitly authorized transition, an existing predecessor exact pin can remain configured for the authenticated peer. A provided binding must match that pin. After enforcement is enabled, both peers SHALL reject an unbound exchange. A queued message can acquire its required transport binding while retaining its original serialized JSON and message ID.

Both peers SHALL verify and explicitly admit clinical-facts `2.0` before selecting it for new clinical-facts messages. While that cutover is pending, openChart SHALL use the mutually admitted clinical-facts `1.0` pairing wherever it can represent the required facts and retractions safely. Before cutover, both peers SHALL reconcile any pre-upgrade clinical-facts delivery that might have applied without a reliable receiver-side acceptance and replay outcome, using its original identity.

Before fixing the pending delivery set, both peers SHALL verify under EB-10 that every fact still subject to correction or withdrawal can be referenced exactly under clinical-facts `2.0`. The check SHALL cover previously delivered facts, including those on ended links, and facts that pending `1.0` deliveries or outstanding reads could introduce. Both peers SHALL complete or cancel outstanding clinical-facts reads and serialize the final compatibility check with the freeze. An unchecked fact SHALL NOT enter the set. If either peer cannot prove compatibility, both peers SHALL defer cutover, retain the authorized `1.0` path, reconcile the original identities without rounding, truncation or substitution, and repeat the check. After cutover, new corrections and withdrawals of compatible historical facts SHALL use `2.0` even when those facts were delivered under `1.0`.

Before enabling new clinical-facts `2.0` traffic, both peers SHALL use separate cutover authority to authenticate, verify and install the same record of pending clinical-facts `1.0` deliveries eligible under EB-10. Ordinary delivery credentials SHALL NOT install or amend this record. Its membership SHALL be immutable after activation. OpenChart SHALL stop creating new clinical-facts `1.0` messages for that peer when it fixes the recorded set and queue new clinical-facts work for `2.0`.

After cutover, openChart SHALL send and accept clinical-facts `1.0` only under that recorded, still-eligible set and the verified original version and digest bound to the exchange. It SHALL reject nonadmitted packets before replay processing and preserve current clinical-facts eligibility across backup and restore under EB-10. Both peers SHALL retire clinical-facts `1.0` only after those deliveries are resolved and their retry and redrive eligibility closes. Patient-link `1.0` SHALL continue under its separate per-peer admission throughout the clinical-facts cutover and afterward. The clinical-facts delivery record SHALL NOT restrict new patient-link exchanges.

#### Scenario: An old fact cannot be withdrawn exactly in 2.0
- **WHEN** a previously delivered fact on a revoked link or a pending `1.0` delivery has a blank identifier or version `9007199254740992`
- **THEN** both peers defer the freeze and retain the authorized `1.0` path until reconciliation and a successful repeat check
- **AND** neither peer rewrites the identifier or version to fit the new schema

#### Scenario: A read overlaps the freeze
- **WHEN** a `1.0` clinical-facts read is in flight during the final compatibility check
- **THEN** the peers either finish the read and check its facts before freezing the delivery set or cancel it and reject its late response
- **AND** no delivery or read can add an unchecked identity between verification and the freeze

#### Scenario: A queued retraction straddles the clinical-facts cutover
- **WHEN** openChart queues a `1.0` retraction and its peer switches new traffic to `2.0` before the retraction outcome is confirmed
- **THEN** openChart retries with the recorded `1.0` bytes, digest and message ID, and the corresponding admission is retained until the eligible delivery settles

#### Scenario: Patient-link exchanges continue after clinical-facts 1.0 retirement
- **WHEN** openChart receives a new authorized and correctly bound patient-link `1.0` message after the peers retire clinical-facts `1.0`
- **THEN** openChart processes it under the patient-link pairing without requiring a clinical-facts delivery record entry
- **AND** a new clinical-facts `1.0` message for the same peer is refused

#### Scenario: Unsupported major version
- **WHEN** an authenticated peer sends a `2.0` message when the receiver supports only MAJOR 1
- **THEN** openChart rejects it with `unsupported_major_version` and changes nothing

#### Scenario: Unadmitted minor version
- **WHEN** an authenticated peer sends a `1.1` message under a contract with only `1.0` admitted, even if its fields match the `1.0` shape
- **THEN** openChart rejects it with `schema_invalid` and changes nothing

### Requirement: PL-13 No PHI in logs, errors, diagnostics or rejection reasons
openChart's logs, error messages, diagnostic bundles and every reason it sends under the two contracts MUST NOT contain names, dates of birth, contact details, identifier values or clinical content. Every reason SHALL use the canonical schema's coded values. Diagnostics SHALL reference messages by `message_id` and `link_id` only.

#### Scenario: An update is rejected
- **WHEN** openChart rejects a demographic message
- **THEN** its log entry and acknowledgement carry the `message_id`, `link_id` and a coded reason, and no demographic value

### Requirement: PL-14 Outbound contract messages use durable delivery
Every message openChart sends under the two contracts SHALL be written to a durable outbound store in the same transaction as the change that caused it. This covers link results, acknowledgements, hold rejections, correction requests, review resolutions, revocations and clinical-fact notifications. openChart SHALL deliver them to the configured openPractice endpoint with retries that reuse the original `message_id`. For clinical retractions, the durable store SHALL preserve the original schema version, digest and validated message bytes for every retry and redrive, and dispatch only while that exact pairing remains admitted to the destination peer. The sender's retry and redrive lifetime SHALL be agreed with the receiver's replay outcome retention under EB-15. Restore SHALL preserve the original identity and pairing. A response that has expired SHALL NOT authorize use of a new message ID to replay the same withdrawal. Before dispatching or retrying a queued review confirmation, openChart SHALL verify that it is the recorded resolution for that link and review, that no newer review has made it stale, and that the link is neither revoked nor superseded. It SHALL withhold a stale or terminal confirmation and record a coded outcome without PHI (PL-13). The pointer-only retraction exception in CF-04 stays tied to facts already published on the ended link. The mechanism SHALL be decided in planning. Delivery MUST NOT rely on `frappe.publish_realtime` or any other site-local event that never leaves the site.

#### Scenario: A queued review confirmation becomes stale before delivery
- **WHEN** a confirmation is queued and the link is revoked or superseded or a newer review opens before an attempted delivery or retry
- **THEN** openChart withholds the stale confirmation and records the coded outcome without PHI

#### Scenario: openPractice is unreachable
- **WHEN** openPractice is unreachable while openChart has acknowledgements to send
- **THEN** the messages stay in the durable store and are delivered with their original `message_id` when openPractice returns

### Requirement: PL-15 openChart operates without openPractice
openChart SHALL operate fully with no openPractice deployment. Patients without an `openpractice` identifier SHALL be created, edited, charted and read exactly as before, and no operation SHALL require either contract. This requirement restates the ratified `expanded-patient-intake` rule that the application must operate without openPractice. It does not modify that rule.

#### Scenario: Standalone installation
- **WHEN** openChart is installed on a clean supported site with no openPractice
- **THEN** migrations complete and the golden-patient intake tests pass

### Requirement: PL-16 openChart honors confidential-communication instructions in every communication it originates
For a patient whose `openpractice` link is established (PL-02) and has status `active` or `identity_review`, openChart SHALL apply the confidential-communication instructions of the latest applied demographic version to every patient communication it originates. After the link is revoked or superseded, openChart SHALL keep honoring the last applied instructions and SHALL NOT drop them because the link ended. Where a hold was open when the link ended (PL-08), openChart SHALL also keep honoring the restrictions of the held versions, which it was already honoring. This includes communications from any system it drives, such as HealthLinc intake (ruling 27). It MUST NOT send to an address or channel that the instructions restrict, and it SHALL use the alternate address or channel they name. While updates are held (PL-08), openChart SHALL honor every restriction in the applied version and in every held version. When an earlier compared version is confirmed, openChart SHALL keep honoring the restrictions it began honoring from any newer held, unapplied version until ordinary update and review processing resolves that version. An unseen snapshot confers no alternate address or channel by its confirmation. A communication that cannot satisfy the instructions SHALL be withheld, and the withholding SHALL be recorded with a coded reason and no PHI in logs (PL-13).

A link that has never been established gives openChart no instructions. openChart SHALL take no restriction, alternate address or alternate channel from its snapshots, because nothing has confirmed that they belong to this patient (⚑ design call 2 in `design.md`). A patient whose only `openpractice` link has never been established is treated as a patient with no link. A patient who also has an established link, or the last applied instructions of an ended one, is governed by those.

#### Scenario: A no-voicemail patient gets an automated reminder
- **WHEN** a HealthLinc flow driven by openChart would leave a voicemail for a linked patient whose instructions carry `no_voicemail`
- **THEN** no voicemail is left, and the communication is sent only through a permitted channel or withheld

#### Scenario: Mail goes to the alternate address
- **WHEN** openChart sends a letter to a linked patient whose instructions carry `no_home_mail` and an alternate address
- **THEN** the letter goes only to the alternate address

#### Scenario: A new restriction arrives in a held update
- **WHEN** a held update adds `no_text_messages` while a date-of-birth review is open
- **THEN** openChart stops sending text messages to that patient at once, even though the held version is not yet applied

#### Scenario: The link is revoked
- **WHEN** a link whose last applied instructions carry `no_home_mail` and an alternate address is revoked, and openChart later sends a letter
- **THEN** the letter goes only to the alternate address, because openChart keeps honoring the last applied instructions

#### Scenario: No permitted channel remains
- **WHEN** a communication can reach the patient only through restricted channels
- **THEN** openChart withholds it and records a coded reason, with no demographic value in the log

#### Scenario: A link that was never confirmed names an alternate address
- **WHEN** a patient's only `openpractice` link has been in `identity_review` since its request and has never been `active`, its snapshot carries `no_home_mail` and an alternate address, and openChart sends the patient a letter
- **THEN** nothing in that snapshot directs the letter: it is never sent to that alternate address, and openChart addresses it as it would for a patient with no link
