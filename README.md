[README (1).md](https://github.com/user-attachments/files/26329552/README.1.md)
# fingerschmaus

> Börek, Matcha, Cookies & Specialty Coffee — handgemacht in Augsburg.

![fingerschmaus](https://img.shields.io/badge/version-1.0.0-001F3F?style=flat-square) ![HTML](https://img.shields.io/badge/HTML-single%20file-F7F5F0?style=flat-square&labelColor=001F3F) ![status](https://img.shields.io/badge/status-in%20progress-brightgreen?style=flat-square)

---

## Was ist das?

Die offizielle Website von **fingerschmaus** — einem kleinen, feinen Café in der Augsburger Innenstadt. Das Projekt entsteht schrittweise und wächst von einer reinen Produktseite zu einem vollständigen Online-Bestellsystem.

---

## Features

- **Produktseite** — vollständiges Menü mit allen Kategorien (Börek, Matcha, Clouds, Kaffee, Cookies)
- **Online Bestellung** — Vorbestellformular mit Miktar-Auswahl, Milch- & Sirup-Optionen, Flavor-Auswahl
- **Responsive** — mobile-first, funktioniert auf allen Geräten
- **Zero dependencies** — eine einzige `index.html`, kein Framework, kein Build-Tool

---

## Roadmap

- [x] Produktseite & Menü
- [x] Bestellformular (Frontend)
- [ ] Stripe Checkout Integration
- [ ] Backend (Node.js + Railway)
- [ ] Push Notifications (Web Push API)
- [ ] Admin Panel — Bestellübersicht & Statistiken
- [ ] Supabase — Datenbank & Realtime

---

## Stack

| Layer | Technologie |
|---|---|
| Frontend | HTML · CSS · Vanilla JS |
| Fonts | Abril Fatface · Montserrat (Google Fonts) |
| Hosting (geplant) | Vercel / GitHub Pages |
| Backend (geplant) | Node.js · Express · Railway |
| Datenbank (geplant) | Supabase |
| Zahlung (geplant) | Stripe Checkout |

---

## Lokale Entwicklung

Kein Build-Schritt nötig — einfach `index.html` im Browser öffnen:

```bash
git clone https://github.com/DEIN_USERNAME/fingerschmaus.git
cd fingerschmaus
open index.html
```

---

## Projektstruktur

```
fingerschmaus/
└── index.html        # Alles in einer Datei — Styles, Markup, Scripts
```

Sobald das Backend hinzukommt:

```
fingerschmaus/
├── index.html
├── backend/
│   ├── index.js      # Express Server       
│   └── package.json
└── README.md
```

---

## Credits

Entwickelt für [fingerschmaus](https://instagram.com/fingerschmaus) · Augsburg  

---

