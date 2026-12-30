# ShareX MegaStable

A frozen, mega-stable fork of ShareX-GPUI for screenshot use: region capture, arrows, brush.

- Base: ShareX/ShareX-GPUI tag v0.5.0, commit 11aa5d4ce8c0746df3d03a851afec2a258f3e837. This is the version already proven in daily use. Newer upstream releases (0.6.0) and the Canary nsh experiment are intentionally not taken.
- Policy: frozen. Only critical fixes. No features, no upstream merges. Lagging upstream by a year is acceptable by design.
- Updates: upstream auto-update is removed. The updater checks only n3vzery/ShareX-MegaStable releases, stable tags only.
- Telemetry: none in the base code (verified by grep for telemetry, analytics, sentry, posthog, mixpanel). Nothing added.
- Uploads to ShareX services: built-in service API keys are permanently empty in code, so no upload can go through a ShareX service account. Uploaders with your own accounts or custom uploaders still work if you configure them.
- License: GPL-3.0, preserved from upstream (LICENSE.txt).
