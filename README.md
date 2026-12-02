# Tournament Tools

Ek hi `index.html` file mein do tools:

- **Point Table**: BGMI (default), Free Fire ya custom points ke saath teams ke match results bharo. Table apne aap ban jata hai. PNG download ya WhatsApp text copy kar sakte ho.
- **Registration**: teams ke liye form link. Data aapki Google Sheet mein jata hai.

## GitHub Pages par daalna

1. GitHub par naya repository banao (jaise `tournament-tools`).
2. **Add file → Upload files** se `index.html` upload karo aur commit karo.
3. **Settings → Pages** kholo. Source mein **Deploy from a branch**, branch `main` aur folder `/ (root)` chuno, phir Save.
4. 1-2 minute baad site `https://<aapka-username>.github.io/tournament-tools/` par chalu ho jayegi.

## Registration ke liye Google Sheet setup (ek baar)

1. Nayi Google Sheet banao.
2. **Extensions → Apps Script** kholo, purana code hatao aur neeche wala paste karo.
3. **Deploy → New deployment → Web app** chuno. *Execute as*: **Me**, *Who has access*: **Anyone**. Deploy karo aur `/exec` wala URL copy karo.
4. Site ke **Registration** tab mein wo URL paste karo. Share link ban jayega, wahi teams ko bhejo.

```js
const HEAD = ['Time','Team','Captain','WhatsApp',
  'P1 Name','P1 ID','P2 Name','P2 ID','P3 Name','P3 ID','P4 Name','P4 ID',
  'Sub Name','Sub ID'];

function clean(v) {
  v = String(v || '').slice(0, 60);
  return /^[=+\-@]/.test(v) ? "'" + v : v;   // sheet formulas se bachav
}

function doPost(e) {
  const sh = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  if (sh.getLastRow() === 0) sh.appendRow(HEAD);
  const d = JSON.parse(e.postData.contents);
  const p = d.players || [];
  const s = d.sub || {};
  const row = [new Date(), d.team, d.captain, d.phone];
  for (let i = 0; i < 4; i++) row.push((p[i] || {}).ign, (p[i] || {}).id);
  row.push(s.ign, s.id);
  sh.appendRow(row.map((v, i) => i === 0 ? v : clean(v)));
  return ContentService.createTextOutput('ok');
}

// Sirf team names wapas deta hai, phone numbers nahi
function doGet() {
  const sh = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  const names = sh.getLastRow() > 1
    ? sh.getRange(2, 2, sh.getLastRow() - 1, 1).getValues().flat()
    : [];
  return ContentService.createTextOutput(JSON.stringify({ teams: names }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

Script badalne par **Deploy → Manage deployments** se nayi version deploy karna padta hai.

## Points rules (default)

| Game | Placement points | Kill |
|------|------------------|------|
| BGMI | 1st 10, 2nd 6, 3rd 5, 4th 4, 5th 3, 6th 2, 7th 1, 8th 1 | 1 |
| Free Fire | 1st 12, 2nd 9, 3rd 8, 4th 7, 5th 6, 6th 5, 7th 4, 8th 3, 9th 2, 10th 1 | 1 |

Apne tournament ke rules alag hon to **Placement points** section mein badal do.

Ranking order: total points, phir WWCD (chicken dinner), phir placement points, phir kills.

## Dhyan rakhne wali baatein

- Point table ka data browser (localStorage) mein save hota hai. Dusre phone ya browser par nahi dikhega.
- Registration link mein Apps Script URL hota hai, isliye link sirf apne teams ko bhejo.
