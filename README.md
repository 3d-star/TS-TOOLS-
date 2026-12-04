# TS Tools

Esports tournament / scrims ke liye registration, slot list, drop list aur point table tool. Ek hi `index.html` file hai, koi server ya install nahi chahiye.

## Files
- `index.html`: poora app
- `README.md`: ye file

## Upload kaise kare
1. `index.html` ko kisi bhi free hosting par daalo (GitHub Pages, Netlify, Cloudflare Pages).
2. Jo https link mile use **Chrome** me kholo. Opera Mini Extreme mode me ye app nahi chalega.
3. Teams ko bhi isi page ka registration link dena hai (neeche dekho).

Download me `.bin` aaye to file ka naam badal kar `index.html` kar do.

## Google Sheet connect (live registration ke liye, ek baar)
1. sheets.google.com par naya blank sheet banao.
2. Extensions > Apps Script kholo, purana code hata do.
3. App me Registration page par **How to connect** > **Copy script code**, aur editor me paste karke Save karo.
4. Deploy > New deployment > Web app.
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Authorise karo. "App not verified" aaye to Advanced > Go to ... > Allow.
6. Web app URL copy karo (`.../exec` par khatam hota hai).
7. App me Registration page par **Connect Google Sheet** dabao, URL paste karo, Test connection, phir Save.

**Code update karne par:** naya script paste karo, phir Deploy > Manage deployments > Edit (pencil) > Version: **New version** > Deploy. URL wahi rehta hai, dobara connect nahi karna.

Sheet me ye banta hai:
- `Registrations` aur `Teams`: app ka data (inhe mat chhedo)
- Har registration ke naam ka alag tab: team code, slot, status (Approved / Pending), team, tag, captain, WhatsApp, drop

## Features
- **Registration link:** link banao, short link (is.gd) ya direct link teams ko bhejo.
- **Slots:** Start slot aur total slots do. End slot apne aap banta hai aur lock rehta hai. Range ke bahar ke slot 🔒 lock rehte hain.
- **Auto-approve:** team ko turant slot milta hai aur last me WhatsApp group ka link aata hai (Group link bharna zaroori hai).
- **Slot confirm ke baad:** team ko sirf slot, team code, match time, group link aur drop dikhta hai.
- **Drop location:** Single team drop (ek location par ek team) ya Multiple team drop (kitni bhi teams).
- **Map poster:** pin par team logo aata hai (logo na ho to slot number).
- **Team code:** `Rh-8710` format. Tournament ka pehla letter capital, team ka pehla letter small, phir 4 digit.
- **Team edit:** list me kisi team par tap karo. Naam, tag, captain, number, slot, drop, players sab badal sakte ho.
- **Notify:** WhatsApp me poora message likha hua khulta hai, bas Send dabana hai.
- **Notify message:** apna message likho aur symbols tap karke jodo.
- **Admin link:** dost ko admin banao. Google Sheet ke through dono ke paas teams, slots aur settings sync rehti hain.
- **Posters:** slot list, drop list, point table image me save aur share.

## Notify message ke symbols
| Symbol | Matlab |
|---|---|
| `{team}` | Team name |
| `{captain}` | Captain |
| `{slot}` | Slot number |
| `{event}` | Event name |
| `{match}` | Match time |
| `{group}` | WhatsApp group link |
| `{code}` | Team code |
| `{drop}` | Drop location |

Jis symbol ki value nahi hoti, wo poori line message se hat jati hai.

## Admin link
1. Registration page par **Admin** dabao (Edit ke bagal me).
2. Link dost ko bhejo. Wo Chrome me kholega to admin ban jayega.
3. Ye link jiske paas hoga wo poori registration manage kar sakta hai. Sirf bharose wale ko do.

Limits:
- Google Sheet connected hona zaroori hai.
- Dono ek saath ek hi cheez badlein to jo baad me save hota hai wahi rehta hai.
- "Import team code" se aayi teams sirf usi phone me rehti hain.
- Theme, logo aur posters har phone me alag rehte hain.

## Dhyan rakho
- Registrations browser me save hoti hain. Registration page par **Download backup** se kabhi kabhi backup le lo.
- Browser data clear karne par local data ud jata hai (Sheet wali teams wapas aa jati hain).
- Sheet update na ho to Registration page par **Sync now** dabao, jo error aaye wahi wajah hai.
