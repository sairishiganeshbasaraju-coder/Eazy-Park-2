# Eazy Park 2.0 – Complete MVP Feature POC

## Included demo flows
- Profile/registration form and vehicle details (local browser storage; no account authentication)
- Facility search, multiple sample facilities and floors
- Slot selection with Available, Occupied and Unknown states
- EV charging and accessible-bay filters
- Booking checkout with UPI/card/cash selection (simulated only)
- Booking confirmation code (not a scannable QR)
- Schematic indoor navigation to selected slot (not live positioning)
- Find My Parked Car
- Parking extension demo
- 15-minute reminder preference (no actual push notification)
- Owner dashboard with static sample occupancy and hardware connection status

## Important
This is a front-end proof of concept. It does NOT include real authentication, cloud database, real-time slot inventory, server-side reservation locking, actual QR generation/scanning, payment processing, push notifications, GPS/indoor positioning, ANPR, ESP32/MQTT, or barrier control. Those require backend services, provider credentials, facility maps and physical hardware. Never use this demo to collect real payment or operate a real barrier.

## Publish on GitHub Pages
Upload all four files directly into the repository root, replacing existing files. Commit to `main`; GitHub Pages should deploy from `main` and `/(root)`. Refresh the published site after deployment. If the iPhone PWA shows an older cached version, close it, reopen Safari and refresh; the service worker cache version is updated.
