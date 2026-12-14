# AIT audit anchors (rehearsal)

**Rehearsal repository of the production installation; not a production audit trail.**

Daily anchors of the AIT Infra central audit log, with RFC 3161 timestamps from two
independent timestamp services. The repository holds hashes and timestamp tokens only;
it contains no audit event content.

## Layout

- `tsa/<service>.pem`: CA certificate chain of each timestamp service (`digicert`, `globalsign`).
  A replaced chain is added as `tsa/<service>-<yyyy-mm-dd>.pem`; existing files never change.
- `anchors/<yyyy>/<mm>/<dd>.json`: anchor record for the UTC day: `anchor_sha256`,
  `previous_anchor_sha256`, the anchor's path in the archive and its timestamp files.
- `anchors/<yyyy>/<mm>/<dd>.<service>.tsr`: RFC 3161 timestamp token for `anchor_sha256`.

## Verify

1. Chain: in date order, each record's `previous_anchor_sha256` equals the previous record's
   `anchor_sha256`, and no day is missing. Read every file in its first committed version;
   a later commit that changes or deletes a file under `tsa/` or `anchors/` is an integrity failure.
2. Timestamps:

       openssl ts -verify -digest <anchor_sha256> \
         -in anchors/<yyyy>/<mm>/<dd>.<service>.tsr -CAfile tsa/<service>.pem

   `genTime` should be shortly after the end of the record's day.
3. With read access to the archive, `Ait.Audit.Verify` also checks the anchor, digest and
   batch hashes down to the audit events.

Commits under `anchors/` are made only by the audit forwarder's deploy key.
Force pushes and branch deletion are blocked for everyone.
