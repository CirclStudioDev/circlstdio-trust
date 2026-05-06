# Data Retention and Deletion Policy

**Effective:** 2026-05-06
**Owner:** Michael Sylvester, Principal

This policy defines how long **The Circle Studios** (d/b/a **CirclStdio**) keeps data, and how it is deleted.

## 1. Principles

1. **Minimize.** We collect only what we need to deliver an engagement.
2. **Time-bound.** Every category of data has a defined retention window.
3. **Honor requests.** Clients can request return or deletion of their data at any time, and we will act without undue delay.
4. **Document destruction.** Deletions of client data are logged; certificates of destruction are available on request.

## 2. Categories and retention periods

| Category | Default retention | On client request |
|---|---|---|
| **Client personal data we Process** (any data the client transfers to us under a DPA) | Duration of the engagement. Deleted within **90 days** of engagement end if no client instruction is received. | Returned and/or deleted within **30 days** of written request. |
| **Client deliverables** (code, designs, documents we produced) | Retained as needed by the client agreement; otherwise archived in version control. Source IP we retain (per the client agreement) is kept indefinitely; client-confidential content is deleted on the same schedule as personal data. |  Deleted on written request, unless retention is required by law. |
| **Engagement working files** (notes, tickets, internal scratch) | 12 months after engagement end. | Deleted on written request. |
| **Communications** (email, chat with client contacts) | 24 months after last contact. | Email threads deleted on request, subject to legal-hold requirements. |
| **Invoices, contracts, and financial records** | **7 years** after engagement end (US tax / accounting requirement). | Not deletable during the statutory retention period. |
| **Website analytics and server logs** | 90 days, rotated. | n/a (no individual identifier kept beyond log rotation under normal circumstances). |
| **Prospect / outbound business-development data** | Until contact opts out, or **24 months** after last engagement, whichever is sooner. | Deleted within 30 days of opt-out request. |
| **Backups** | Per provider defaults (typically 30–90 days). Personal data in backups is purged on the next backup cycle after deletion from primary systems. | Best-effort expedited purge on request. |

## 3. How we delete

- **Cloud-hosted data** (Google Workspace, GitHub, Cloudflare, Railway): deleted via the provider's deletion APIs / interfaces. Backups roll off per the provider's documented schedule.
- **Local copies on work devices:** deleted using OS-level secure-delete on encrypted volumes. Because devices use full-disk encryption, deletion of an encryption key effectively renders data unrecoverable.
- **Printed materials** (rare): cross-cut shredded.
- **Subprocessor data:** we instruct each subprocessor to delete client data on the same timeline; their compliance is their contractual obligation to us.

## 4. Legal holds

If we receive a credible legal hold, the affected data is preserved and the deletion clock is paused for that data only, until the hold is lifted. We will inform the client of any legal hold affecting their data unless prohibited by law.

## 5. Certificates of destruction

On written request, we will provide a written certification listing:
- The categories deleted.
- The systems from which deletion occurred.
- The deletion date.
- Any data retained under a statutory exception, with the basis for retention.

## 6. Subprocessor data flow

Where client data has been transferred to a subprocessor (see [`subprocessors.md`](./subprocessors.md)):
- We initiate deletion at each subprocessor as part of the same request.
- For subprocessors that retain backup copies on a defined cycle, we record the latest expected purge date and report it to the client.

## 7. Exceptions

Any deviation from this policy must be documented in writing and approved by the security lead, and disclosed to the affected client where it affects their data.

---

_Requests: support@circlstdio.io_
