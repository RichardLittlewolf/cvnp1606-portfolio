# Patch strategy memo
**To:** Maya, technical reviewer; Riley Chen, IT Manager  
**Subject:** ACME branch patch governance — CVNP1606-W15-015  
**Date:** December 6, 2026

## Ring rationale
The pilot ring receives patches first so that application crashes, printing problems, VPN failures and driver conflicts can be found before they affect the branch fleet. Production devices are separated from pilot devices to prevent competing policies. Maya must approve promotion to production.

## Deferral value choices
The lab pilot uses 0 days for quality updates and 7 days for feature updates, with deadlines of 2 and 7 days and a 1-day restart grace period. Production uses 7 and 30 days respectively, deadlines of 3 and 14 days, and a 2-day grace period. This gives ACME a seven-day quality-update evaluation window and a longer feature-update compatibility window. Active hours are 8 AM to 5 PM; both rings have a 10-day feature uninstall period. The production group is empty in the lab; this is a deliberate safety boundary, not a production deployment. Any exception to deferrals requires a documented security risk, scope, approval, expiration and review date.

## Monitoring strategy
Review Intune > Reports > Windows updates > Windows Update Distribution Report and its per-device version detail. Review feature/expedited update status reports when applicable, ring assignment status, last check-in times, and pilot application tests (printing, VPN and business apps). Review daily during the pilot window. A policy marked Running is not evidence that a patch installed. Require recent check-ins, at least 95% current and no unresolved critical failures before seeking approval; with a one-device pilot, require that device to be healthy.

## Continuity and recovery proof
- **Rollback path:** Pause the relevant production update type immediately if a pilot regression occurs. Record the policy, affected update, time and approval. For already affected devices, obtain approval to uninstall the problematic update if supported; feature rollback is limited by the configured uninstall window and available recovery files. Verify backups/recovery readiness before disruptive work. Restore affected services and confirm normal operation before resuming. Pausing alone does not remove an installed patch.
- **Monitoring signal:** Failed installation status or error codes, stale check-ins, pilot application crashes, boot failures and quality-update version distribution. The current report shows one device on an older release and no current devices.
- **Escalation trigger:** Pause and notify Maya if 10% or more of pilot devices fail, any critical business application crashes, or a device cannot boot. For a one-device pilot, one failure meets the threshold. Escalate a suspected widespread Microsoft regression to Microsoft support. Investigate isolated failures and stale reports before approving rollout. Resume only after fresh evidence and Maya's approval.

**Decision:** Hold production promotion; the current lab report is stale at device level and does not prove pilot installation health. No real production change is authorized by this memo.
