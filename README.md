# Eazy Park 2.0 – POC app

This is an installable Progressive Web App (PWA) prototype. It is designed to be opened in Safari on iPhone and added to the Home Screen.

## Included
- Explore a sample parking facility and select a demo slot
- Create/cancel a local demo booking
- Demo booking confirmation code
- Save vehicle registration locally
- Demo Find My Car route text
- Sample parking-owner dashboard
- Basic offline caching after first successful load

## Important limitations
This is not yet a production app. It has no real login, cloud database, payment gateway, actual QR code, live navigation, ANPR, ESP32/sensor connection, or real-time occupancy. Demo bookings and vehicle details are stored only in the browser on that device. The dashboard uses sample data.

## Install on iPhone
1. Publish the contents of this folder to an HTTPS static host (for example, a hosting service that supports static sites).
2. Open the published HTTPS address in Safari.
3. Tap Share → Add to Home Screen → Add.
4. Launch Eazy Park from the new Home Screen icon.

A PWA must be served over HTTPS (localhost is the development exception). Simply opening index.html as a file will not enable full installation/offline behaviour.

## Next engineering phase
1. Choose and configure a cloud backend (authentication + database).
2. Move bookings and vehicles from local storage into the database.
3. Add server-side booking validation and slot locking to prevent double booking.
4. Generate signed/scannable QR tickets.
5. Add payment provider integration only after backend booking flow is secure.
6. Connect the hardware gateway using authenticated APIs/MQTT, with UNKNOWN/fault occupancy state and safe barrier control kept local to certified barrier hardware.
