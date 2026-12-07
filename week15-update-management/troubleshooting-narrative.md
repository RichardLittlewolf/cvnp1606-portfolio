# Troubleshooting narrative
1. The production ring creation workflow was interrupted before the policy was saved, and the only reported managed device had stale update information.
2. I checked the update ring list first and found only the pilot policy. Later I checked the quality update distribution and per-device report.
3. I recreated the production ring with the planned settings, included ACME-Standard and excluded ACME-Pilot-Devices.
4. Saving the policy fixed the missing production ring. For the stale device, my next step would be to verify connectivity and request an authorized sync, then check its update history.
5. I verified that two policies appeared as Running and that the production ring showed 7-day quality and 30-day feature deferrals. The update report still did not verify a successful installation.
6. Separating the rings protects the pilot from conflicting settings, while holding production approval until current telemetry is available reduces the risk of spreading a bad update.
