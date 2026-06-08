# Defender Validation Checklist

## Purpose

This checklist supports defensive review after suspected Active Directory persistence.

It is not an incident response plan by itself. It is a focused validation aid for persistence mechanisms covered in the lab.

## Replication and Credential Material

- [ ] Are any non-DC accounts able to replicate directory secrets?
- [ ] Are replication permissions limited to expected domain controller and directory service accounts?
- [ ] Has KRBTGT exposure been assessed?
- [ ] Was the KRBTGT reset process completed correctly if exposure occurred?
- [ ] Are service or machine account hashes exposed?

## AD CS and Certificate Trust

- [ ] Is AD CS present in the environment?
- [ ] Are CA private keys exportable or weakly protected?
- [ ] Are certificate templates overly permissive?
- [ ] Are unexpected certificates being issued for privileged identities?
- [ ] Is PKINIT being used unexpectedly?
- [ ] Are certificate authentication events reviewed against expected administrative behavior?

## SIDHistory and Group Paths

- [ ] Do any users have unexpected SIDHistory values?
- [ ] Do privileged groups contain nested group paths?
- [ ] Are protected group memberships reviewed recursively?
- [ ] Are new or unusual group links visible in privileged access paths?

## AdminSDHolder and Protected Objects

- [ ] Does AdminSDHolder contain unexpected ACEs?
- [ ] Do protected group ACLs match expected baselines?
- [ ] Are protected object permissions changing after cleanup?
- [ ] Has SDProp behavior been considered during remediation?

## Group Policy

- [ ] Are new or modified GPOs linked to privileged OUs?
- [ ] Do GPOs contain unexpected logon, logoff, startup, or shutdown scripts?
- [ ] Are suspicious scripts or binaries present in SYSVOL?
- [ ] Is GPO delegation overly permissive?
- [ ] Are GPO scope and security filtering expected?
- [ ] Are suspicious execution events correlated with logon activity?

## Analyst Note

Effective Active Directory remediation requires validating identity, trust, permissions, group inheritance, certificate authentication, and policy execution paths. A password reset alone may not remove persistence.
