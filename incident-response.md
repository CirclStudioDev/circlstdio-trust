# Incident Response

**Effective:** 2026-05-06
**Owner:** Michael Sylvester, Principal — incident commander

This document describes how **The Circle Studios** (d/b/a **CirclStdio**) responds to security incidents affecting client data, and how affected clients are notified.

## 1. What counts as a security incident

A security incident is any actual or reasonably suspected:
- Unauthorized access to client data.
- Loss, theft, or unauthorized disclosure of client data.
- Unauthorized alteration or destruction of client data.
- Compromise of an account or credential with access to client data.
- Compromise of a device used to access client data.
- Any event that qualifies as a reportable data breach under applicable law (GDPR, UK GDPR, CCPA, US state breach laws).

Routine, low-severity events that don't result in a Security Incident — for example, blocked phishing attempts, failed brute-force attempts on a properly authenticated account — are not in scope.

## 2. How to report

| Source | How |
|---|---|
| **External reporters** (researchers, clients, partners, anyone) | Email **support@circlstdio.io** with subject prefix `[SECURITY]` |
| **Personnel** | Notify the security lead immediately by phone or signal (out-of-band of any potentially compromised channel) |

The security mailbox is monitored during business hours (Pacific Time) and on a best-efforts basis outside business hours. We commit to acknowledge external incident reports within **24 hours**.

## 3. Response phases

### Phase 1 — Detect and triage (within 1 hour of awareness)
- Confirm the report.
- Assign a severity (low / medium / high / critical).
- Begin a written incident log: timestamps, actions, decisions.

### Phase 2 — Contain (within 4 hours of confirmation)
- Revoke compromised credentials, rotate keys, isolate affected systems or accounts.
- Snapshot or preserve evidence where it won't worsen the incident.

### Phase 3 — Notify affected clients (within 24 hours of confirmation)

If the incident involves personal data of a client:
- We notify the client's designated security contact by email **without undue delay and in any case no later than 24 hours after we become aware**.
- Notification includes, to the extent known at the time:
  - Nature of the incident.
  - Categories and approximate volume of data and data subjects affected.
  - Likely consequences.
  - Measures taken or proposed.
  - Contact for further information.
- If full information isn't available within 24 hours, we send an initial notification and follow up as facts develop.

### Phase 4 — Eradicate and recover
- Remove the root cause.
- Restore affected services from clean backups where applicable.
- Verify the environment is no longer compromised before resuming normal operations.

### Phase 5 — Post-incident review (within 14 days of closure)
- Written post-mortem covering: timeline, root cause, what worked, what didn't, corrective actions and owners.
- Share an appropriate version with the affected client on request.

## 4. Cooperation and assistance

We will:
- Provide the client with information sufficient for them to meet their own notification obligations to data subjects, regulators, or partners.
- Cooperate in good faith with investigations, including those by data protection authorities.
- Where the client is required to send notifications to data subjects, reimburse reasonable, documented costs to the extent the incident resulted from our failure to comply with our obligations.
- Where contractually required, provide credit monitoring or identity-theft protection services for individuals affected.

We will **not** make a public statement about an incident affecting a client without that client's prior consent, unless required by law.

## 5. Continuous improvement

- Annual tabletop exercise covering at least one realistic incident scenario (credential compromise, lost device, subprocessor breach).
- Post-mortem corrective actions are tracked to closure.
- This document is reviewed annually or after a material incident.

---

_Report a security issue: **support@circlstdio.io** (subject `[SECURITY]`)_
