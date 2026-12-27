MY FINANCE TRACKER — VERSION 4

New reminder features:
- Create any reminder with title, category, optional amount, date and time
- Repeat: none, daily, weekly, monthly, yearly
- Advance alerts: due date, 1 day, 3 days, 7 days, or 1 and 3 days before
- Upcoming and overdue lists
- Mark complete; recurring reminders advance to next occurrence
- Edit, delete, reopen completed reminders
- Android/browser Notification API permission and alerts while the app is open
- V2/V3 data is retained at the same origin; reminder data is added without deleting existing records

IMPORTANT NOTIFICATION LIMIT:
This offline-first PWA can check dates and show browser notifications while the app is running/visible (and on focus). It cannot guarantee notifications at a future time when the app is fully closed or the device is offline. Reliable closed-app Android push notifications require a push server, internet delivery, service-worker push support, and user subscription. This build does not pretend to provide guaranteed background alarms.

UPDATE:
1. Export a backup from your current app.
2. Replace all hosted V3 files with V4 files at the SAME HTTPS domain and path.
3. Open Chrome online, reload/reopen the installed app, and wait for V4 to load.
4. Go to Reminders → Enable Android notifications and allow permission.
5. Test by creating a reminder a few minutes ahead while the app remains open.
6. Test offline app opening separately; do not rely on closed-app offline notifications.

All data is local to the same browser origin/device. Export backups regularly.
