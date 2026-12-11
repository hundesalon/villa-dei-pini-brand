---
id: villa-dei-pini-brand
titel: Villa dei Pini – Markenmaterial
art: projekt
bereich: Villa dei Pini
status: live
sichtbarkeit: oeffentlich
kurz: Materialablage der Marke – Logo, Farben, Schriften, freigegebene Fotos und Ankunftsfilm – mit festen Adressen für Claude Design und Canva.
stand: 2026-12-11
gestartet: 2026-08
tech: [SVG, PNG, CSS-Tokens, Markdown]
hosting: GitHub (Rohdatei-Adressen)
repo: https://github.com/hundesalon/villa-dei-pini-brand
verwandt: [villa-dei-pini-website, villa-vermietung]
---

## Ziel & Scope
Eine Stelle für das Markenmaterial von www.villadeipini.de, damit Werkzeuge wie Claude Design oder Canva die Dateien über eine feste Adresse laden können. Kein Programmcode.

## Technische Umsetzung
- `logo.svg` (Farbe über `currentColor`), Logo-PNGs in Pinien-Grün und Kalkweiß (3000 px), `tokens.css` mit allen Farb- und Schriftwerten.
- `brand-guide.md` (Regeln), `canva-uebertragung.md` (Übertrag nach Canva), `fonts/`, `photos/`, `video/`.
- Die Website nutzt eine eigene Kopie der Tokens (`villa-dei-pini-website/brand/tokens.css`).

## Status
- 2026-08-10 — Markenmaterial angelegt, Ankunftsfilm in beiden Endfassungen ergänzt.
- Zwei Instagram-Profilbilder (`instagram-profile-limewash.png`, `-pine.png`) liegen noch außerhalb von Git.

## Offene TODOs
- [ ] Instagram-Profilbilder committen oder bewusst ausschließen.
- [ ] Prüfen, ob die Rohdatei-Adressen funktionieren, solange das Repo privat ist.

## Entscheidungen
- 2026-12-11 — Eigener Steckbrief (bisher im Website-Steckbrief mit erfasst), Regel Ordner = id = Repo.
