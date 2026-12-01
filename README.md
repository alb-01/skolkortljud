# Digitalt Skolkort (Pauliskolan)

PWA med levande QR-kod och adminpanel, med Supabase som databas.

| Fil | Vad |
|---|---|
| `index.html`, `style.css`, `script.js` | Elevens app: elev-ID och lösenord, kort, levande QR, offline-läge |
| `sw.js`, `manifest.json` | PWA: offline-cache och installation |
| `admin.html`, `admin-style.css`, `admin-script.js` | Adminpanel: närvaro, statistik, elever, CSV-import och export |

Inloggning: eleven skriver elev-ID och lösenord (kontrolleras mot tabellen `students`). Admin skriver ett lösenord.
