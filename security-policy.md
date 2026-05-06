# Information Security Policy

**Effective:** 2026-05-06
**Owner:** Michael Sylvester, Principal — designated security and data-protection lead
**Review cadence:** Annually, or after a material incident or change in scope

This is the written information security policy for **The Circle Studios** (d/b/a **CirclStdio**). It defines the controls we apply to client data and to our own systems. Controls are aligned to SOC 2 Common Criteria and to GDPR Article 32 / CCPA reasonable-security obligations.

## 1. Scope

This policy applies to:

- All CirclStdio personnel (employees, contractors, and any approved subprocessors).
- All systems, devices, and accounts used to deliver client services.
- All client data — including personal data — that we receive, process, or store.

## 2. Roles

- **Security and data-protection lead:** Michael Sylvester, Principal. Single point of contact for client security questions, breach notification, and DPA correspondence.
- **Personnel:** Bound by written confidentiality obligations before being granted access to client data.

## 3. Access control

### 3.1 Personnel access
- Access to client data is granted on a **need-to-know** basis, scoped to the engagement.
- Access is revoked immediately when an engagement ends or a person's role no longer requires it.
- No shared accounts. Each person has individual credentials.

### 3.2 Authentication
- **Multi-factor authentication (MFA)** is enabled on every account that holds or can reach client data — email, code repositories, cloud consoles, password manager, identity provider.
- Passwords are stored only in an encrypted password manager. No plaintext passwords in files, notes, or chat.
- Strong password policy: minimum 16 characters or randomly generated.

### 3.3 Device security
- All work devices have **full-disk encryption** enabled (BitLocker / FileVault).
- Auto-lock after 10 minutes of inactivity.
- OS, browsers, and security-relevant software are kept current.
- Endpoint anti-malware is active.

### 3.4 Physical access
- Client data is processed at our private office and home-office workspaces. No data is processed on shared, public, or unattended devices.
- Printed materials containing client data are shredded after use.
- We do not operate our own data centers. Physical security at hosted infrastructure is the responsibility of the relevant subprocessor (see `subprocessors.md`).

## 4. Data handling

### 4.1 Classification
We treat **all client data as confidential by default**. Personal data and credentials are treated as sensitive.

### 4.2 Storage
- Client data is stored only in approved locations: client-provisioned systems, our encrypted laptops, and the subprocessors listed in `subprocessors.md`.
- We do not store client data on personal devices, personal cloud accounts, or removable media.

### 4.3 Transmission
- All data in transit uses TLS 1.2+ (HTTPS, SSH, SFTP, encrypted email-in-transit).
- Sensitive material exchanged with clients uses end-to-end-encrypted channels or password-protected archives with the password sent out-of-band.

### 4.4 Minimization
We ask clients to provide the smallest set of data needed to perform the engagement, and we prefer access via least-privileged credentials over data export wherever practical.

### 4.5 Retention and deletion
See [`data-retention.md`](./data-retention.md). Default: client data is deleted within 30 days of engagement end on written request, or within 90 days otherwise.

## 5. System and network security

- Production code we build for clients is delivered through their environments — we do not host client production systems unless explicitly contracted.
- Where we host development or staging assets, those run on the subprocessors listed in `subprocessors.md`.
- Network firewalls and provider-default protections are in place on all hosted environments. We rely on the security posture of the underlying providers (Cloudflare, Railway, GitHub, Google Workspace) for DDoS, network-layer, and infrastructure controls.
- No client production credentials are stored in source control. Secrets are kept in encrypted secret managers (e.g., Cloudflare/Railway env vars, password manager).

## 6. Change and code management

- All code is version-controlled in Git.
- Changes to client-facing systems require review before deployment where a review process exists in the client's repo.
- Production deploys are logged. CI/CD pipelines record who deployed what, and when.

## 7. Logging and monitoring

- Account access logs (Google Workspace, GitHub, Cloudflare, Railway) are retained per the provider's defaults and reviewed if a security event is suspected.
- Critical accounts have login alerts enabled.

## 8. Vulnerability management and testing

- **Annual external penetration test** of client-facing assets we operate.
- **Annual internal review** covering account hygiene, access permissions, dependency vulnerabilities, and configuration drift.
- Dependencies are kept current. Critical CVEs are patched within 7 days of public disclosure where the affected component is in active use.
- A vulnerability disclosure channel is published at [`vulnerability-disclosure.md`](./vulnerability-disclosure.md).

## 9. Backup and continuity

- Source code is backed up via the underlying Git provider (GitHub).
- Client deliverables are recoverable from version control.
- We do not hold authoritative copies of client production data; production backups are the client's responsibility unless explicitly contracted.

## 10. Subprocessors

A current list is maintained at [`subprocessors.md`](./subprocessors.md). Each subprocessor we use has been selected for security posture, has a published privacy/security program, and is bound by terms at least as protective as the client agreement under which their service is invoked. Changes to the subprocessor list are announced **at least 30 days before the change takes effect**.

## 11. Confidentiality

All personnel and approved subcontractors sign written confidentiality agreements before being granted access to client data. Confidentiality obligations survive engagement end.

## 12. Personnel security

- Background-appropriate diligence on any subcontractor before granting access to client data.
- Annual security and privacy refresher covering phishing, credential hygiene, secure communication, and data handling.
- Documented offboarding: credential revocation, device wipe of any client artifacts, and confirmation of return/deletion.

## 13. Incident response

See [`incident-response.md`](./incident-response.md). Headline: clients are notified of confirmed security incidents affecting their data **without undue delay and no later than 24 hours** after we become aware, by email to their designated security contact.

## 14. Acceptable use

Personnel are prohibited from:
- Using client data for any purpose other than performing the engagement.
- Storing client data on unmanaged personal devices or accounts.
- Disclosing client data to anyone outside the engagement without written authorization.
- Installing unauthorized software on devices used to access client data.

## 15. Insurance

CirclStdio carries Commercial General Liability insurance with limits not less than **$1,000,000 per occurrence** during all active engagements. Certificates of insurance are available to clients on request.

## 16. Compliance

We commit to comply with applicable data-protection law, including GDPR, UK GDPR, and CCPA, with respect to data we process under client agreements. Detail in [`privacy-policy.md`](./privacy-policy.md).

## 17. Exceptions

Any deviation from this policy in service of a specific client engagement must be documented in writing and approved by the security lead. Documented exceptions are reviewed annually.

## 18. Changes to this policy

Material changes are announced via the public CHANGELOG. Where a change reduces a commitment that an existing client is relying on, affected clients are notified in advance.

---

_Questions: support@circlstdio.io_
