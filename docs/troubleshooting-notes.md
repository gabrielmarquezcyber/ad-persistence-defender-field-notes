# Troubleshooting Notes

## Purpose

This document captures practical troubleshooting lessons from the lab.

The value is not only that the persistence mechanisms worked. The value is understanding the operational friction that can occur during validation.

## Lessons

| Issue | Lesson |
|---|---|
| DNS resolution issues | Validate name resolution directly against the expected domain controller before assuming authentication failure. |
| Architecture mismatch | Tool architecture matters. A failed x64 binary does not always mean the technique failed. |
| Windows path handling over SCP | Windows paths and shell quoting can break file transfer workflows. |
| PKINIT failure | Certificate authentication depends on the correct domain controller, certificate path, and authentication flow. |
| SSH rendering issues | PowerShell flags may render poorly over remote shells while still executing correctly. |
| GPO application failure | GPO link, scope, filtering, and script path must all be correct before execution occurs. |
| Missing logon script | Path confusion can block execution even when the policy object appears configured. |

## Security Operations Value

Troubleshooting matters in security work because false assumptions can cause analysts to misclassify a persistence mechanism as failed, remediated, or irrelevant.

A defender should validate the environment, the control path, the evidence source, and the expected behavior before drawing conclusions.
