# Data Processing Agreement (Template)

**Version:** 1.0 — 2026-05-06

This is the standard Data Processing Agreement ("DPA") that **The Circle Studios** (d/b/a **CirclStdio**) ("Processor") offers to clients ("Controller") whose engagements involve the processing of personal data. It is designed to satisfy GDPR Article 28, UK GDPR, and CCPA / CPRA service-provider requirements.

This DPA is incorporated into the parties' Master Services Agreement, Statement of Work, or other commercial contract (the "Agreement"). In the event of a conflict between this DPA and the Agreement on a data-protection matter, this DPA controls.

> Clients with their own DPA are welcome to propose it in place of this template; we will negotiate in good faith.

---

## 1. Definitions

Capitalized terms not defined here have the meanings given in the Agreement, GDPR, UK GDPR, or CCPA, as applicable.

- **"Personal Data"** — any information relating to an identified or identifiable natural person, or that applicable Data Protection Law defines as personal data, personal information, or an equivalent term.
- **"Processing"** — any operation performed on Personal Data, as defined under GDPR Article 4(2).
- **"Data Protection Law"** — all data protection and privacy laws applicable to Processing under the Agreement, including GDPR (EU 2016/679), UK GDPR, the Swiss FADP, and the CCPA / CPRA.
- **"Subprocessor"** — any third party engaged by Processor to Process Personal Data on Controller's behalf.
- **"Standard Contractual Clauses"** — the EU SCCs in Commission Implementing Decision (EU) 2021/914.
- **"Security Incident"** — any breach of security leading to accidental or unlawful destruction, loss, alteration, unauthorized disclosure of, or access to, Personal Data.

## 2. Scope and roles

2.1 Controller appoints Processor to Process Personal Data only as necessary to provide the services described in the Agreement (the "Services").

2.2 Controller is the **Controller** (or **Business**, under CCPA) of the Personal Data. Processor is the **Processor** (or **Service Provider**, under CCPA).

2.3 The categories of Personal Data and Data Subjects, and the purposes of Processing, are described in **Schedule 1**.

## 3. Processor obligations

Processor will:

3.1 **Process only on documented instructions.** Process Personal Data only as instructed by Controller, including the instructions in the Agreement and this DPA. Processor will inform Controller if it considers an instruction to violate Data Protection Law.

3.2 **No secondary use.** Not Sell or Share Personal Data, and not retain, use, or disclose Personal Data for any purpose outside the direct business relationship with Controller, except as required by law. Processor certifies it understands these restrictions (CCPA § 1798.140(ag)(1)).

3.3 **Confidentiality.** Ensure persons authorized to Process Personal Data are bound by confidentiality.

3.4 **Security.** Implement appropriate technical and organizational measures, described in **Schedule 2**, designed to ensure a level of security appropriate to the risk.

3.5 **Subprocessing.** Engage Subprocessors only under written terms at least as protective as this DPA. The current Subprocessor list is at https://github.com/CirclStudioDev/circlstdio-trust/blob/main/subprocessors.md. Processor will notify Controller at least **30 days** before adding or replacing a Subprocessor; Controller may object for reasonable cause.

3.6 **Data Subject requests.** Promptly inform Controller of any request received from a Data Subject and assist Controller, by appropriate technical and organizational measures, to respond.

3.7 **Cooperation.** Provide reasonable assistance to Controller for data protection impact assessments, prior consultations with supervisory authorities, and responses to regulatory inquiries.

3.8 **Security Incident notification.** Notify Controller of a Security Incident affecting Controller's Personal Data **without undue delay and in any event no later than 24 hours** after becoming aware. The notification will include the information described in [`incident-response.md`](https://github.com/CirclStudioDev/circlstdio-trust/blob/main/incident-response.md).

3.9 **Deletion or return.** At the end of the Agreement, and at Controller's election, return or delete all Personal Data, except where retention is required by law. Processor's deletion practices are described at [`data-retention.md`](https://github.com/CirclStudioDev/circlstdio-trust/blob/main/data-retention.md).

3.10 **Audits.** Make available the information necessary to demonstrate compliance with this DPA. Where written documentation is insufficient, Controller (or its appointed auditor) may, on reasonable prior notice and during business hours, conduct an audit, no more than once per twelve months absent a Security Incident or regulatory request, subject to confidentiality.

## 4. International transfers

4.1 Where Processing involves the transfer of Personal Data from the EEA, UK, or Switzerland to a country that does not benefit from an adequacy decision, the parties incorporate the **EU Standard Contractual Clauses** (Decision (EU) 2021/914) by reference, with:
- **Module 2** (Controller to Processor) applying as the default.
- **Module 3** applying where Controller acts as a Processor on behalf of its own controller.
- For UK transfers: the **UK International Data Transfer Addendum** is incorporated by reference, with the UK as governing jurisdiction.
- For Swiss transfers: the SCCs are interpreted to provide equivalent protection under the Swiss FADP, with the Swiss Federal Data Protection and Information Commissioner as the competent authority.

4.2 The information necessary to populate the SCC Annexes is in **Schedules 1 and 2**.

## 5. Liability

Each party's liability under this DPA is governed by the limitation-of-liability provisions of the Agreement, save where Data Protection Law requires otherwise.

## 6. Term and survival

This DPA is effective on the Effective Date of the Agreement and remains in force for as long as Processor Processes Personal Data on Controller's behalf. Sections governing confidentiality, deletion, audits, liability, and survival continue thereafter.

## 7. General

7.1 In the event of a conflict between this DPA and the Agreement, this DPA controls on data-protection matters.

7.2 This DPA may be amended only by written agreement of both parties.

7.3 If any provision is held unenforceable, the remainder remains in effect.

7.4 Governing law and forum are as set out in the Agreement, except where Data Protection Law mandates otherwise.

---

## Schedule 1 — Description of Processing

| Item | Detail |
|---|---|
| **Subject matter** | Provision of the Services described in the Agreement / Statement of Work. |
| **Duration** | The term of the Agreement, plus the retention windows in Section 3.9. |
| **Nature and purpose** | As required to deliver the Services — typically implementation, migration, integration, or advisory work involving Controller's systems and the Personal Data Controller transfers for that purpose. |
| **Categories of Data Subjects** | Controller's customers, end-users, employees, contacts, and any other individuals whose data Controller transfers to Processor for the Services. |
| **Categories of Personal Data** | Identifiers (name, email, phone), contact data, account and engagement metadata, content of communications, and any other Personal Data Controller transfers under the Agreement. |
| **Sensitive Data** | Not requested. Controller agrees not to transfer special-category or sensitive Personal Data unless expressly authorized in writing, in which case enhanced controls in Schedule 2 apply. |
| **Frequency** | Continuous for the duration of the engagement. |
| **Retention** | As described in [`data-retention.md`](https://github.com/CirclStudioDev/circlstdio-trust/blob/main/data-retention.md). |
| **Processor's status under CCPA** | Service Provider. |

For SCC Annex I:
- **Data exporter:** Controller (details in the Agreement signature block).
- **Data importer:** The Circle Studios, 10112 Ruggles Mansion, Las Vegas, Nevada 89166, United States.
- **Competent supervisory authority:** the authority with primary jurisdiction over the data exporter.

## Schedule 2 — Technical and organizational measures

The measures below summarize the controls maintained by Processor. The full, version-controlled policy is at [`security-policy.md`](https://github.com/CirclStudioDev/circlstdio-trust/blob/main/security-policy.md).

| Control area | Implementation |
|---|---|
| **Access control (logical)** | Individual user accounts; MFA on every system holding or reaching client data; least-privilege; immediate revocation on offboarding or engagement end. |
| **Access control (physical)** | Work performed at private premises. No on-prem data centers; physical security at hosted infrastructure is the responsibility of subprocessors with relevant SOC 2 / ISO 27001 attestations. |
| **Authentication** | Strong passwords stored in an encrypted password manager; MFA mandatory; no shared credentials. |
| **Encryption — at rest** | Full-disk encryption (BitLocker / FileVault) on all work devices. Cloud storage encrypted by the provider. |
| **Encryption — in transit** | TLS 1.2+ for all transmission. SSH / SFTP for non-HTTP transfers. |
| **Logging and monitoring** | Account access logs retained per provider defaults; alerts on suspicious authentication events. |
| **Vulnerability management** | Annual external and internal penetration testing. Critical CVEs patched within 7 days. Dependency review. |
| **Change management** | Source-controlled code; reviewed deploys where the client environment supports it. |
| **Confidentiality** | Personnel and subcontractors bound by written confidentiality before access. |
| **Personnel training** | Annual security and privacy refresher; phishing-resistance practices. |
| **Incident response** | Documented IR process; client notification within 24 hours of awareness; post-mortems. See [`incident-response.md`](https://github.com/CirclStudioDev/circlstdio-trust/blob/main/incident-response.md). |
| **Data minimization** | Engagement-specific data only; least-privileged access in lieu of bulk export where possible. |
| **Backup and recovery** | Source code and deliverables backed up via Git providers. We do not hold authoritative production data unless contracted. |
| **Subprocessor management** | Public list at [`subprocessors.md`](https://github.com/CirclStudioDev/circlstdio-trust/blob/main/subprocessors.md); 30-day change notice; contractual flow-down. |
| **Insurance** | Commercial General Liability ≥ $1,000,000 per occurrence. |

---

## Signatures

| Controller | Processor |
|---|---|
| _Name:_ | The Circle Studios |
| _Title:_ | _Name:_ Michael Sylvester |
| _Signature:_ | _Title:_ Principal |
| _Date:_ | _Signature:_ |
|  | _Date:_ |

---

_Questions: support@circlstdio.io_
