# Constitution check and implementation plan

Before design, verify explicit clinician authority and separate staff and service roles.
Use OC Patient and namespaced identifiers, a pair lock and an encrypted decision record
committed with the patient. Bind status to the authorized subject without draft details.
Use the existing signed history for provenance, withdrawals and correction. Keep the
connector off unless configured. Standalone operation and prior contracts remain intact.

After design, test a lost refusal and a lost confirmation, cross-office refusal,
mismatch review, pre-signature holds, signed draft idempotency, deadline expiry,
withdrawal and teardown. No exception to the five constitution principles is needed.
Protection applies independently of the paired product. No live or publication authority.
