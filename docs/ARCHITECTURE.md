# Architecture

## Overview
The app is a Flutter client. The existing Nextcloud instance remains the single source of truth:
`https://cloud.neurocloud.my.id`.

The mobile app talks directly to Nextcloud over HTTPS:
- WebDAV: `/remote.php/dav/files/{username}/...`
- OCS API: `/ocs/v2.php/...` with the required OCS request header.

No new storage server or duplicate database is introduced.

## Authentication
1. User enters the Nextcloud server URL and username.
2. User authenticates with a Nextcloud app password (recommended).
3. Validate credentials with a low-impact authenticated WebDAV request.
4. Store app password using Keychain (iOS) / Android Keystore via secure storage.
5. Provide logout that removes locally stored credentials.

Do not embed credentials in source code, logs, analytics, crash reports, or URLs.

## File operations
Use WebDAV for directory listing (PROPFIND), upload (PUT), download (GET), create folder (MKCOL), move/rename (MOVE), and delete (DELETE). Escape path segments correctly and handle HTTP status codes. Use OCS for capabilities and supported metadata such as quota where available.

## Upload safety
- Keep an app-private temporary file while uploading.
- Track queued, uploading, verifying, completed, failed and paused states.
- Verify server response and, where practical, compare size/ETag or re-read metadata.
- Clean temporary capture files only after confirmed successful upload.
- Retry with bounded backoff; avoid duplicate destination names using collision-safe naming.
- For large uploads, implement a tested resumable/chunked strategy only after verifying server compatibility; do not assume a chunking extension.

## Cloud Camera
Capture through the device camera into app-private cache/documents, not directly into the system photo gallery. Upload to a user-configurable Nextcloud folder (default: `NEURO-CLOUD/Photos`). After server confirmation, remove the temporary copy. If upload fails, retain it for retry. Manual download is a separate explicit action.

## WhatsApp Business backup (Android only)
WhatsApp's data is not all available to third-party apps. Implement user-mediated access to shared media/documents using Android Storage Access Framework / selected folder access where supported, with persisted URI permissions. Scan accessible folders, maintain an upload index, and deduplicate using stable file metadata plus content hash where feasible. Do not promise access to WhatsApp private databases or messages. Background work is best-effort and subject to Android OS scheduling, battery restrictions and permission state. Do not delete source files.

Suggested server folder:
`NEURO-CLOUD/WhatsApp Business/{Images,Videos,Documents,Audio,Voice Notes,Other Files}`.

## iOS
iOS supports the common cloud file manager, camera upload and explicit Photos/Files import/download. iOS does not permit unrestricted monitoring of another app's private WhatsApp storage. Keep WhatsApp auto-backup Android-only.

## Suggested feature modules
- core: config, errors, networking, secure storage, theme
- auth: server setup, login, logout
- files: WebDAV client, models, listing, operations
- uploads: queue, retry, verification, progress
- camera: capture and cloud upload
- gallery: remote images and videos
- backup_android: SAF folder selection, scanner, index and worker
- settings: backup preferences, destination folders, account

## Privacy and security
- HTTPS only; validate certificates normally.
- Never disable TLS checks.
- Redact Authorization headers and credentials from logs.
- Use least-privilege dedicated Nextcloud account / app password.
- Explain folder access and backup scope to the user.
- Ask before enabling broad media/folder access.
