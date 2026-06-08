# Active Directory Persistence - Defender-Focused Field Notes

| Field | Details |
|---|---|
| Status | Completed authorized lab artifact |
| Role Alignment | SOC Analyst, MDR Analyst, Security Analyst, Detection Engineering, Incident Response, Identity Security |

## Executive Summary

Active Directory persistence is not one technique. It is a set of abuse patterns across identity, replication, Kerberos trust, certificate trust, object permissions, group inheritance, and policy deployment.

This project translates controlled lab execution into defender-focused validation logic. The core lesson is that password resets are not enough if persistence remains in replication rights, Kerberos trust, certificate trust, SIDHistory, nested groups, AdminSDHolder ACLs, or GPO execution paths.

## Objective

This project documents Active Directory persistence techniques from an authorized lab environment and translates them into defender-focused validation logic.

The goal is not to publish a walkthrough, flag guide, credential dump, or reusable attack chain. The goal is to explain how persistence can survive normal remediation steps and what defenders should validate after suspected domain compromise.

## What This Proves

This artifact demonstrates practical understanding of:

- Active Directory persistence mechanisms.
- Kerberos trust abuse.
- AD CS certificate-based persistence.
- SIDHistory and nested group privilege paths.
- AdminSDHolder / SDProp permission propagation.
- GPO-based execution paths.
- Defender validation logic after domain compromise.
- Public-safe documentation of sensitive security work.

## Lab Scope and Safety Note

This work was performed in an authorized training lab environment.

This repository does not include:

- Flags or room answers.
- Raw credential dumps.
- Raw Kerberos ticket blobs.
- Passwords, secrets, or reusable credential material.
- Full offensive command chains.
- Instructions for unauthorized persistence.

Screenshots are included only where they support defender understanding, validation logic, or troubleshooting lessons.

## Reviewer Proof Map

This repository is designed to be reviewed quickly. Start here:

| Proof Area | What It Shows | Start Here |
|---|---|---|
| AD CS Persistence | Certificate trust can enable password-agnostic identity persistence if CA private key material is exposed. | [AD CS persistence chain](#ad-cs-persistence-chain) |
| SIDHistory Persistence | Effective privilege may exist through token attributes rather than direct group membership. | [SIDHistory evidence](#sidhistory-and-nested-groups) |
| Nested Group Persistence | Privileged access may hide through recursive group membership paths. | [Nested group evidence](#sidhistory-and-nested-groups) |
| AdminSDHolder / SDProp | Protected group permissions can regenerate from a template ACL. | [AdminSDHolder evidence](#adminsdholder--sdprop) |
| GPO Logon Script Persistence | Group Policy can create domain-scale execution paths. | [GPO evidence](#gpo-logon-script-persistence) |
| Defender Validation | Each technique maps to concrete checks defenders can perform. | [Defender validation checklist](#defender-validation-checklist) |
| Troubleshooting | Real operator friction was documented and resolved during the lab. | [Troubleshooting lessons](#troubleshooting-lessons) |

## Supporting Documentation

| Document | Purpose |
|---|---|
| [Technique Matrix](docs/technique-matrix.md) | Maps each persistence class to abuse mechanism, persistence value, and defender validation logic. |
| [Defender Validation Checklist](docs/defender-validation-checklist.md) | Provides a checklist defenders can use after suspected Active Directory persistence. |
| [Troubleshooting Notes](docs/troubleshooting-notes.md) | Captures practical lab troubleshooting lessons relevant to real security operations work. |

## Technique Matrix

| Technique | Abuse Mechanism | Persistence Value | Defender Validation |
|---|---|---|---|
| DCSync | Replication permissions allow directory secret replication. | Credential material can be retrieved from the domain controller without logging into it directly. | Audit replication permissions, identify non-DC accounts with replication rights, review directory replication activity. |
| Golden Ticket | KRBTGT hash enables forged Ticket Granting Tickets. | Domain-wide Kerberos trust can be abused even after many password resets. | Validate KRBTGT exposure, complete proper KRBTGT reset process, review Kerberos anomalies. |
| Silver Ticket | Service or machine account hash enables forged service tickets. | Access can be forged for a specific service without contacting the domain controller for every event. | Compare host and service logs against DC Kerberos events, review service account exposure. |
| AD CS | CA private key exposure or certificate trust abuse enables certificate-based authentication. | Persistence can survive normal account password rotation. | Review CA key protection, certificate templates, certificate issuance, PKINIT activity, and unexpected certificate authentication. |
| SIDHistory | Additional SIDs in the logon token grant effective privilege. | Privilege may not appear as direct group membership. | Inspect SIDHistory attributes and alert on unexpected privileged SID values. |
| Nested Groups | Privilege is inherited through recursive group paths. | Privileged access can be hidden several groups deep. | Review recursive group membership paths into protected groups. |
| AdminSDHolder / SDProp | Protected group ACLs inherit from the AdminSDHolder template. | Removed permissions may return after SDProp applies the template. | Inspect AdminSDHolder ACLs and compare protected group ACLs to baselines. |
| GPO Logon Script | Group Policy deploys script execution through domain policy. | Normal logon activity can trigger code execution across scoped systems. | Review GPO links, SYSVOL scripts, GPO delegation, scope, filtering, and suspicious logon script activity. |

## Screenshot Index

| Screenshot | Evidence Area | What It Shows |
|---|---|---|
| [01-adcs-ca-private-key-exportable.png](screenshots/01-adcs-ca-private-key-exportable.png) | AD CS | CA private key material is software-backed and exportable in the lab environment. |
| [02-adcs-ca-pfx-exported-to-disk.png](screenshots/02-adcs-ca-pfx-exported-to-disk.png) | AD CS | CA PFX material exported to disk in the lab. |
| [03-adcs-forged-admin-client-cert.png](screenshots/03-adcs-forged-admin-client-cert.png) | AD CS | Forged certificate created for an administrative identity using exposed CA material. |
| [04-adcs-rubeus-pkinit-tgt-success-public.png](screenshots/04-adcs-rubeus-pkinit-tgt-success-public.png) | AD CS / Kerberos | PKINIT successfully requested a TGT using certificate authentication. Raw ticket material was removed. |
| [05-adcs-forged-cert-ticket-injection-dc-access.png](screenshots/05-adcs-forged-cert-ticket-injection-dc-access.png) | AD CS / Kerberos | Ticket-based authentication enabled administrative access in the lab environment. |
| [06-sidhistory-lowpriv-user-da-access.png](screenshots/06-sidhistory-lowpriv-user-da-access.png) | SIDHistory | Low-privileged user gained effective privileged access through SIDHistory. |
| [07-nested-groups-domain-admin-path.png](screenshots/07-nested-groups-domain-admin-path.png) | Nested Groups | Privileged access was reachable through nested group membership. |
| [08-adminsdholder-full-control-template.png](screenshots/08-adminsdholder-full-control-template.png) | AdminSDHolder | AdminSDHolder template grants unexpected Full Control in the lab. |
| [09-sdprop-domain-admins-full-control.png](screenshots/09-sdprop-domain-admins-full-control.png) | SDProp | Permission propagated to protected group ACLs through SDProp behavior. |
| [10-gpo-logon-script-configured.png](screenshots/10-gpo-logon-script-configured.png) | GPO | GPO logon script configured in the lab. |
| [11-gpo-logon-script-callback-success.png](screenshots/11-gpo-logon-script-callback-success.png) | GPO | Logon-script execution produced a callback in the controlled lab environment. |

## AD CS Persistence Chain

AD CS persistence is especially important because certificate-based authentication can survive normal password resets.

In this lab chain:

1. The CA private key was exportable.
2. The CA PFX was exported.
3. A forged certificate was created for an administrative identity.
4. Certificate authentication was used to request a Kerberos TGT through PKINIT.
5. The resulting ticket enabled administrative access in the lab.

### Visual Evidence

![CA private key exportable](screenshots/01-adcs-ca-private-key-exportable.png)

*CA private key material was exportable in the controlled lab environment.*

![CA PFX exported](screenshots/02-adcs-ca-pfx-exported-to-disk.png)

*CA PFX material was exported to disk in the lab.*

![Forged administrator certificate](screenshots/03-adcs-forged-admin-client-cert.png)

*A certificate was created for an administrative identity using exposed CA material.*

![PKINIT TGT success](screenshots/04-adcs-rubeus-pkinit-tgt-success-public.png)

*Certificate authentication successfully requested a Kerberos TGT. Raw ticket material was removed from the public screenshot.*

![Ticket-based DC access](screenshots/05-adcs-forged-cert-ticket-injection-dc-access.png)

*Ticket-based authentication enabled administrative access in the controlled lab environment.*

### Defender Interpretation

If CA private key material is exposed, password rotation alone is not enough. Defenders should validate CA key protection, certificate issuance history, certificate templates, PKINIT activity, and unexpected certificate-based authentication.

Defender validation note: Strong signals include CA key exposure risk, certificate issuance history, PKINIT activity, and privileged certificate authentication that does not match expected administrative behavior.

## SIDHistory and Nested Groups

SIDHistory and nested group membership can both hide effective privilege.

A user may appear low-privileged through direct group membership but still receive privileged access through:

- SIDHistory token values.
- Recursive group paths.
- Indirect membership in protected groups.

### Visual Evidence

![SIDHistory privileged access](screenshots/06-sidhistory-lowpriv-user-da-access.png)

*A low-privileged user had effective privileged access through SIDHistory in the lab.*

![Nested group path](screenshots/07-nested-groups-domain-admin-path.png)

*Privileged access was reachable through nested group membership rather than direct membership.*

### Defender Interpretation

Defenders should not rely only on direct group membership review. Effective privilege requires checking SIDHistory, recursive group membership, protected groups, and token-level privilege paths.

Defender validation note: High-value signals include unexpected SIDHistory values, indirect privileged group paths, and privilege that appears in effective access rather than direct membership.

## AdminSDHolder / SDProp

AdminSDHolder acts as a permission template for protected Active Directory objects. SDProp periodically applies that template to protected groups and accounts.

This matters because defenders may remove a suspicious permission from a protected group and still see it return later if the AdminSDHolder template was not cleaned.

### Visual Evidence

![AdminSDHolder template permission](screenshots/08-adminsdholder-full-control-template.png)

*Unexpected Full Control permission existed on the AdminSDHolder template in the lab.*

![SDProp propagated permission](screenshots/09-sdprop-domain-admins-full-control.png)

*The permission propagated to a protected group through SDProp behavior.*

### Defender Interpretation

After suspected domain compromise, defenders should inspect AdminSDHolder ACLs, protected group ACLs, and SDProp-driven permission changes. Cleaning only the visible protected group may not be enough.

Defender validation note: Monitor AdminSDHolder ACL changes, protected group ACL drift, and permissions that reappear after cleanup.

## GPO Logon Script Persistence

Group Policy can create domain-scale execution paths. A malicious or unauthorized logon script can turn normal authentication activity into execution.

### Visual Evidence

![GPO logon script configured](screenshots/10-gpo-logon-script-configured.png)

*A GPO logon script was configured in the controlled lab environment.*

![GPO logon script callback](screenshots/11-gpo-logon-script-callback-success.png)

*Logon-script execution produced a callback in the controlled lab environment.*

### Defender Interpretation

GPOs should be treated as high-impact execution control. Defenders should review linked GPOs, SYSVOL content, script paths, GPO delegation, security filtering, and suspicious changes to logon, logoff, startup, or shutdown scripts.

Defender validation note: Monitor GPO link changes, SYSVOL script changes, delegation changes, and logon-script execution correlated across scoped hosts.

## Defender Validation Checklist

Use this checklist after suspected Active Directory persistence:

- [ ] Are any non-DC accounts able to replicate directory secrets?
- [ ] Are replication permissions limited to expected domain controller and directory service accounts?
- [ ] Has KRBTGT exposure been assessed?
- [ ] Was the KRBTGT reset process completed correctly if exposure occurred?
- [ ] Are service or machine account hashes exposed?
- [ ] Is AD CS present in the environment?
- [ ] Are CA private keys exportable or weakly protected?
- [ ] Are unexpected certificates being issued for privileged identities?
- [ ] Is PKINIT being used unexpectedly?
- [ ] Do any users have unexpected SIDHistory values?
- [ ] Do privileged groups contain nested group paths?
- [ ] Are protected group memberships reviewed recursively?
- [ ] Does AdminSDHolder contain unexpected ACEs?
- [ ] Do protected group ACLs match expected baselines?
- [ ] Are new or modified GPOs linked to privileged OUs?
- [ ] Do GPOs contain unexpected logon, logoff, startup, or shutdown scripts?
- [ ] Are suspicious scripts or binaries present in SYSVOL?
- [ ] Is GPO delegation overly permissive?
- [ ] Are GPO scope and security filtering expected?
- [ ] Are suspicious execution events correlated with logon activity?

## Troubleshooting Lessons

Several issues required troubleshooting during the lab:

| Issue | Lesson |
|---|---|
| DNS resolution issues | Validate name resolution directly against the expected domain controller before assuming authentication failure. |
| Architecture mismatch | Tool architecture matters. A failed x64 binary does not always mean the technique failed. |
| Windows path handling over SCP | Windows paths and shell quoting can break file transfer workflows. |
| PKINIT failure | Certificate authentication depends on the correct DC, certificate path, and authentication flow. |
| SSH rendering issues | PowerShell flags may render poorly over remote shells while still executing correctly. |
| GPO application failure | GPO link, scope, filtering, and script path must all be correct before execution occurs. |
| Missing logon script | Path confusion can block execution even when the policy object appears configured. |

## Security Operations Value

This project is relevant to SOC, MDR, security analyst, identity security, and Active Directory defense work because it shows how persistence can live outside obvious user passwords.

The main defender lesson:

Password resets are not enough if persistence exists in replication rights, Kerberos trust, certificate trust, SIDHistory, nested groups, AdminSDHolder ACLs, or GPO execution paths.

## Limitations

- Controlled lab environment only.
- No production systems.
- No unauthorized targets.
- No raw credential material.
- No raw Kerberos ticket blobs.
- No full offensive walkthrough.
- No claim of enterprise-scale detection coverage.
- Screenshots support concept validation, not full production monitoring.
- These checks are necessary but not always sufficient in large, hybrid, or heavily delegated enterprise environments.
