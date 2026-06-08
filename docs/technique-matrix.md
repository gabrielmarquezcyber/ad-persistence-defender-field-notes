# Technique Matrix

## Purpose

This document maps Active Directory persistence classes to defender-focused validation logic.

The goal is to help analysts reason about where persistence may remain after initial remediation.

## Matrix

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

## Defender Takeaway

Password resets are only one part of remediation. Persistence may remain in replication rights, Kerberos trust, certificate trust, object attributes, recursive group membership, protected-object ACLs, or policy-based execution.
