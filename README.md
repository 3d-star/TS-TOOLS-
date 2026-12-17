# Arav Arena

Esports registration, point table and poster app. Founder: **Joy**

## Files
- `index.html`: app (open in a browser)
- `arena-sheet-script.gs`: Google Sheet backend (for the host only)

## Host setup (one time)
1. Create a new Google Sheet.
2. Open **Extensions → Apps Script**, delete the old code and paste `arena-sheet-script.gs`.
3. **Deploy → New deployment → Web app**. Execute as: **Me**, access: **Anyone**.
4. Allow the permissions and copy the URL ending in `/exec`.
5. Connect your Sheet URL in the app under **Profile**.
6. **Profile → Arav Arena → Create arena**.
7. Tap **Copy invite code** and send it to your members.

After changing the script: **Deploy → Manage deployments → Edit → New version**.

## Member join
1. Open the app and create a profile with your name and number.
2. **Profile → Arav Arena → Join with invite code**.

## Roles
The person who creates the arena is the **Owner**. Only the owner assigns roles.

| Action | Owner | Admin | Moderator | Visitor |
|---|---|---|---|---|
| View tables | ✅ | ✅ | ✅ | ✅ |
| Create tables, registrations, rooms | ✅ | ✅ | ✅ | ❌ |
| Open a room | ✅ | ✅ | ✅ | With join code |
| Delete | ✅ | ✅ | ❌ | ❌ |
| Assign roles, remove members | ✅ | ❌ | ❌ | ❌ |

Role rules apply to shared (synced) data. A visitor can create local tables on their own phone, but these are not shared.

## Features
- Result scanning from screenshots (app OCR, with a Google API on/off switch)
- Saved lobby screenshots
- Screenshot verification for follow / subscribe tasks (needs internet, not 100% reliable)
- Search by team name or slot number on the event page

## Important
- Share the invite code and Sheet only with people you trust.
- Sharing data needs internet. Sync runs about every 25 seconds.
- The app file contains a default backend ID in `CONFIG.sid`. Check it before making the file public.
- Back up regularly (Profile → Backup).
