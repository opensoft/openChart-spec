## 1. Ratification And Contract Alignment

- [ ] 1.1 Run `openspec validate define-openpractice-boundary --strict` on the exact revision proposed for ratification. Record the OpenSpec version, timestamp, revision, exit code and output.
- [ ] 1.2 Obtain Brett Heap's ratification. He stamps `Ratified by` and changes `Status` from `draft` to `ratified` in `proposal.md`, in the same revision. The 2026-11-14 and 2026-11-15 rulings recorded in `design.md` are not ratification. No Spec Kit feature is created before this task is complete.
- [ ] 1.3 Compare this change with `opensoft/openPractice-spec` change `define-mvp-practice-foundation` on five things:
  - the canonical schema digests cited in PL-04 against that change's `contracts/SHA256SUMS`;
  - the contract names `openpractice-ehr-patient-link` and `openpractice-ehr-clinical-facts`;
  - the admitted exact wire versions, starting with `1.0` only, and the schema digest of each;
  - the namespaces `openpractice` and `openchart`;
  - the issuer requirements: PL-03 here against EB-02 there.

  Record both revisions and each digest pair. A mismatch blocks the handoff.
- [ ] 1.4 Verify the ruling 93 EHR disposition for items 6–8 approved and landed through [openPractice-spec PR #116](https://github.com/opensoft/openPractice-spec/pull/116) at `fb20b27`. Verify the exact patient-link and clinical-facts schema digests for the version pair proposed for admission on openPractice main, and record the owning revisions and digests against PL-04. Separately obtain task 1.2 ratification before openChart adoption. The agent and gateway items remain in PR #7.
- [ ] 1.4a Rehearse cutover on a synthetic test peer. Before freezing the delivery set, test delivered facts on active and ended links, pending deliveries and concurrent reads. Prove an incompatible `1.0` identifier or version blocks the freeze without rewriting the fact. Verify the authorized `1.0` path remains available, settle or cancel outstanding reads, reconcile and repeat the check atomically with the freeze. Verify new `2.0` withdrawals and corrections of compatible `1.0` facts. Verify authenticated digest binding, matching peer admissions, refusal of identical JSON with a wrong pinned digest, acceptance of an eligible unseen `1.0` delivery and an original `1.0` retry after cutover, refusal of a fresh or expired clinical-facts `1.0` message or one whose sanitized contents changed, including expiry during processing, refusal of a cohort change by ordinary delivery credentials, and reconciliation of uncertain pre-upgrade delivery. Also rehearse a predecessor sender during the explicitly agreed `1.0` binding rollout, current admission after restore, a fresh bound patient-link `1.0` exchange during the legacy drain and again after clinical-facts `1.0` retirement, a canceled `1.0` read's late response, and interrupted installation at the largest supported pending backlog. Before production activation separately verify the landed digests for both clinical-facts versions, current peer admissions and the recorded disposition of pending `1.0` deliveries under PL-12.
- [ ] 1.5 Obtain Brett Heap's disposition of the ⚑ design calls in `design.md` ("Design calls for owner review"): established links (PL-02, PL-07 to PL-10, PL-16), instructions from a link that has never been established (PL-16), confirming such a link (PL-06), terminal `revoked` and `superseded` states (PL-02, PL-06, PL-08, PL-11, PL-16), and what openChart expects back for a correction request (PL-10, PL-11). Also record the owner's disposition of the companion rules they rely on: `define-mvp-practice-foundation` EB-08 (design call F-24, republishing after a confirmation that applied an older version) and EB-09 (design call F-22, closing a request whose link ends before it is decided). Compare them with any matching rule that `define-mvp-practice-foundation` adopts for a correction request arriving through a link in review (its EB-09).

## 2. Governance Prerequisites (Routed Open Questions)

- [ ] 2.1 Open Question 1: adopt openChart's constitution through separate governance (it is the unfilled template today). Then perform a meaningful Constitution Check before the plan phase. This gate blocks the plan phase.
- [ ] 2.2 Open Question 2: record which separately governed change introduces clinician-authored encounters, diagnoses and procedures. Until it lands, CF-06 applies: the capability result is false and reads return `no_billable_facts`. This gate blocks billable publication only.
- [ ] 2.3 Open Question 3: closed by ruling 31 (openPractice owns the administrative appointment; openChart owns the encounter). Verify that this change still carries no appointment operations, which wait for a later MINOR version.
- [ ] 2.4 Open Question 4: decide how PL-09 projects when a patient has established links from two openPractice issuers. This blocks the plan phase for PL-09.

## 3. Spec Kit Handoff

- [ ] 3.1 Create the single openChart Spec Kit feature for `define-openpractice-boundary` from the assembly root. It covers both capabilities. Record immutable two-way links between the feature and this change.
- [ ] 3.2 Verify that the feature maps every requirement (PL-01 to PL-16 and CF-01 to CF-06) and every scenario to executable tasks, without copying them here. The plan names and scopes the dedicated integration role (ruling 18), and chooses the durable outbound mechanism (PL-14).

## 4. openChart Realization

- [ ] 4.1 Complete the linked feature. Contract tests validate every message against the canonical schemas at the recorded digests, and run against an openPractice double. The feature covers:
  - issuer configuration, exact per-peer version and digest admission, and validation before application processing. Exercise admitted `1.0`, unsupported major, unadmitted minor, undeclared envelope and payload fields, and another peer's pin;
  - the dedicated integration role;
  - the deterministic "agree" check and the namespace-aware identity decision;
  - single-resolver review and revocation;
  - the version store and projection;
  - the date-of-birth suspension;
  - edit refusal and correction requests, through established links only;
  - durable outbound delivery;
  - the publication surface reporting no billable facts;
  - both defined retraction codes with synthetic fixtures, including a single resource entered in error, an Encounter and accompanying facts withdrawn with no cause, a previously published fact retracted after the link ends, and refusal to emit a reason code on any other message.
- [ ] 4.2 Attach evidence for each of these:
  - standalone installation, with the golden-intake round trip and no openPractice;
  - conflicts go to review and never merge;
  - case 2 is never confirmed;
  - a current authorized confirmation for the matching link, subject and review applies only the snapshot the reviewer compared, returns its applied version, and uses normal update and hold processing for later republication;
  - late, replayed, mismatched and unauthorized confirmations make no state change, and queued stale or terminal confirmations are withheld before send or retry;
  - a revoked or superseded link never becomes `active` again, and its open holds are cancelled;
  - edits to the projected fields of a patient with an established link are refused and routed;
  - a link that has never been established refuses no edit, sends no correction request, applies and projects nothing, and gives no communication instructions;
  - no PHI appears in logs or reasons;
  - no patient-reported statement is published as a diagnosis;
  - no billing, coverage or guarantor data is stored;
  - all fixtures are synthetic.

## 5. Consumer Handoff And Archive

- [ ] 5.1 Publish the passing openChart revision and the admitted exact wire versions and matching schema digests to openPractice.
- [ ] 5.2 Land the code and spec leg pull requests and the assembly root pin bump. Then archive this change and promote both capabilities, after re-running strict validation on the final revision.
