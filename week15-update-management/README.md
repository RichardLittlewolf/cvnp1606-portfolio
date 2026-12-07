# Week 15 — Cloud Updates, Remote Actions, and Reporting
**Ticket:** CVNP1606-W15-015 | **Date:** December 6, 2026

## Scenario
ACME needs a controlled branch patch rollout after missed updates. The goal is to test updates on a small pilot, protect production continuity and establish authorization for remote actions.

## Tools and steps
VMware Workstation, Windows 11, Microsoft Intune, PowerShell and GitHub. Booted the lab VM, accessed ACME Lab, created two update rings, created the empty ACME-Standard group and excluded pilot devices from production. Reviewed quality update distribution and device details, inspected remote action menus, and configured Delivery Optimization for HTTP blended with peering behind the same NAT, targeting the empty standard group. The Delivery Optimization screenshots show configuration and assignment before creation; saved status and device application are not verified in the supplied evidence.

## Results
Both update rings were created and show Running. Pilot group has one device; standard group has none. The quality update report shows one device on an older release and zero on the latest monthly security release shown. Pending and failed counts are not available. Recommend investigation and hold production promotion. No destructive remote actions were executed.

## Deliverables
- [Update ring documentation](update-ring-documentation.md)
- [Patch strategy memo](patch-strategy-memo.md)
- [Remote actions checklist](remote-actions-checklist.md)
- [Rollout health summary](rollout-health-summary.md)
- [Troubleshooting narrative](troubleshooting-narrative.md)
- [AI disclosure](ai-disclosure.md) and [AI validation](ai-validation.md)

## Evidence
See [Screenshots](Screenshots/) for December 6 lab evidence. W15-02 shows the booted desktop; W15-03 portal access; W15-04 through W15-12 ring configuration and assignment; W15-13 and W15-14 quality update reports; W15-15 and W15-16 remote action menus; W15-17 and W15-18 Delivery Optimization. Snapshot Manager evidence was not supplied and should be added if available. Sensitive identifiers are masked in packaged screenshots. The instructor's evidence script must be run locally to generate evidence-report.txt before submission; a file-presence check does not prove policy application.

## What I Can Do Now
I can use Intune to set up pilot and production update rings for ACME, review patch reports and plan safe recovery when an update causes problems.

## AI disclosure
ChatGPT assisted with navigation, mission/quiz help and drafting; see the disclosure and validation files. Review the portfolio card and put it in your own words before submitting.
