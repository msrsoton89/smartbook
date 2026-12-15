# SmartBook

SmartBook is an offline-first personal phonebook PWA.

## Included in version 1.0
- Bengali-first responsive interface
- Light and dark themes
- Add, edit, view and delete contacts
- Two phone numbers, email, address, birthday, work and notes
- Favorites and contact groups
- Search across contact details
- Call and WhatsApp shortcuts
- Local IndexedDB storage
- JSON backup and restore
- PWA manifest, app icon and service worker

## Deploy
Publish the repository root with GitHub Pages or another static HTTPS host. Service worker and install support require HTTPS (or localhost).

## Important
Contacts are currently stored in this browser/device using IndexedDB. Clearing browser site data can remove local contacts. Use Tools → Backup regularly. Firebase Google/phone authentication, encrypted cloud sync, PIN and biometric lock are **not included yet** and are planned for a later phase.
