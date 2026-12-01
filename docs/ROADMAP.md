# Roadmap

## Phase 0 — Repository foundation
- [x] Document product scope and technical constraints
- [ ] Generate Flutter project skeleton and platform folders
- [ ] Add CI checks (format, analyze, tests)

## Phase 1 — App foundation
- [ ] Theme and navigation shell (Home, Files, Camera, Backup, Profile)
- [ ] Server URL configuration
- [ ] Secure credential storage
- [ ] Login and logout

## Phase 2 — Nextcloud integration
- [ ] WebDAV PROPFIND directory listing
- [ ] Upload / download
- [ ] Create folder, move/rename, delete with confirmation
- [ ] OCS capabilities and quota display when supported
- [ ] Unit and integration tests against a test account

## Phase 3 — Cloud Camera
- [ ] Camera capture to app-private temporary storage
- [ ] Upload queue, progress, retry and verification
- [ ] Clean temporary file only after confirmed upload
- [ ] Cloud Gallery and manual download

## Phase 4 — File experience
- [ ] Search, sort, recent and favorites
- [ ] Photo/video/document preview
- [ ] Share links and shared items (with explicit user action)

## Phase 5 — Android WhatsApp Business backup
- [ ] User selects accessible WhatsApp Business media folder(s)
- [ ] Initial scan for existing accessible files
- [ ] Incremental scan for new files
- [ ] Deduplication and upload index
- [ ] Wi-Fi/mobile data preferences
- [ ] Background upload worker with OS constraints
- [ ] Progress, pause, retry and error reporting
- [ ] Never delete source WhatsApp files

## Phase 6 — iOS polish and release
- [ ] iOS camera and Files/Photos integration
- [ ] iOS secure storage and permissions
- [ ] Device testing and accessibility
- [ ] Android release signing setup (user-owned keys)
- [ ] iOS archive/signing through macOS + Xcode
