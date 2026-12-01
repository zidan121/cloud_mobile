# NEURO CLOUD Mobile

Flutter client for the existing NEURO CLOUD Nextcloud server.

## Platforms
- Android
- iOS

## Server
- Base URL: https://cloud.neurocloud.my.id
- Protocols: Nextcloud WebDAV and OCS API

## Product scope
- Glassmorphism-inspired blue/lavender interface
- Nextcloud login using a dedicated app password
- Cloud file browser, upload, download, preview, favorites and recent items
- Cloud Camera: capture to an app-private temporary file, upload, verify, then clean up the temporary file; never auto-save to the device photo gallery
- Manual download to the device
- Upload queue with retry/resume-safe behavior and server-side verification
- Android-only WhatsApp Business media/document backup, subject to user-granted access to shared WhatsApp folders and Android background execution limits
- Optional media backup on iOS using user-approved Photos/Files access; no private WhatsApp container access

## Important behavior
- Never delete the only local copy until the server confirms the upload.
- Never delete original WhatsApp files automatically.
- Store credentials in platform secure storage; never commit secrets.
- Do not hardcode user credentials or app passwords.
- Do not assume the server's external-storage mount path or total capacity; read supported server metadata and clearly label unavailable values.

## Getting started
Install Flutter stable and run `flutter doctor`, then create the platform project with:

```bash
flutter create --org id.my.neurocloud --project-name neuro_cloud .
flutter pub get
flutter run
```

See `docs/ARCHITECTURE.md` and `docs/ROADMAP.md` for implementation decisions.
