# Update ring documentation
Ticket: CVNP1606-W15-015 | December 6, 2026

| Setting | ACME-Ring-1Pilot | ACME-Ring-2-Standard |
|---|---|---|
| Quality deferral | 0 days | 7 days |
| Feature deferral | 7 days | 30 days |
| Quality deadline | 2 days | 3 days |
| Feature deadline | 7 days | 14 days |
| Restart grace period | 1 day | 2 days |
| Feature uninstall period | 10 days | 10 days |
| Included group | ACME-Pilot-Devices (1 device) | ACME-Standard (0 devices) |
| Excluded group | None | ACME-Pilot-Devices |
| Active hours | 8 AM–5 PM | 8 AM–5 PM |
| Auto reboot before deadline | No | No |

Both rings appear in the saved policy list as Running for quality and feature updates. This confirms policy creation, not installation success. The production group is intentionally empty for safe lab testing. The pilot name in the portal lacks the extra hyphen before Pilot. Screenshots W15-04 through W15-12 support the configuration. Production deadline screenshots were captured during the first creation attempt; verify the saved properties if possible.
