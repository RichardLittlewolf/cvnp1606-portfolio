# Remote actions checklist
Ticket CVNP1606-W15-015 — proposed ACME authorization boundaries.

| Action | Purpose | Authorization | Reversibility | Ticket documentation |
|---|---|---|---|---|
| Sync | Request Intune check-in and pending policy processing | Technician | Non-destructive; request itself cannot be undone | Device, reason, request time, last check-in, result |
| Restart | Reboot endpoint to complete maintenance | Technician with user coordination | Temporary disruption; unsaved work cannot be recovered by undoing restart | Device, reason, user notice, time, return-to-service check |
| Remote lock | Lock supported lost-device platforms | Technician under approved lost-device procedure | User can unlock with valid credentials where supported | Device, loss report, authorization, time, result |
| Wipe | Reset device; full wipe removes data | Manager approval; authorized senior tech executes | Irreversible without backup/recovery | Device identity, approval, reason, wipe options, backup/recovery, time and result |
| Retire | Remove management and supported corporate data while preserving personal data where applicable | Manager approval; authorized senior tech executes | Not directly reversible; re-enrollment needed | Device, ownership, approval, data impact, time, unenrollment verification |
| Fresh Start | Refresh Windows and remove applications; user data retention depends on selected option | Manager approval; authorized senior tech executes | Not directly reversible; recovery/reinstallation may be required | Device, approval, backup, retention option, downtime, time, verification |

Before any action, verify device identity, platform support, RBAC permissions, ownership, approval and user impact. For data-affecting actions verify backups and recovery arrangements. Check Device action status afterward and record actual outcome. Remote lock is not assumed available on Windows; use the supported lost-device response for that platform.

## Lab evidence
W15-15 shows Sync and Restart; W15-16 shows Retire, Wipe and Fresh Start. Remote lock was not verified on this Windows endpoint. Menus were inspected only; no remote action was triggered during this exercise.
