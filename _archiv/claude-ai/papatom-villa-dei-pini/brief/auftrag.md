# Auftrag an Claude Design

Lies `brief/design-brief.md` und `brief/content.md` in diesem Projekt und erstelle in ZWEI Schritten:

## Schritt 1: Brand Identity

Der Name steht fest (**Villa dei Pini**), der Kernsatz steht fest („Dieses Öl kann man nicht kaufen. Man muss uns kennen.") — KEIN Naming, KEINE neuen Slogans. Deine Arbeit ist die Ausführung der im Brief entschiedenen Richtung:

1. **Gutssiegel als SVG:** zwei verschränkte Pinienkronen über einer Schattenlinie — einfarbig, prägefähig (eine Strichlogik, keine Verläufe), funktioniert groß auf Papier und klein als Favicon. Dazu die Wortmarke „Villa dei Pini — Ceglie Messapica".
2. **Farbpalette (5 Rollen als Hex):** dominantes Kalkweiß, dunkles Pinien-Grün, Öl-Gold als schmaler Akzent + 2 Funktionstöne deiner Wahl. Öl-Gold nie flächig.
3. **Typografie (Google Fonts + Fallbacks):** Antiqua mit Steinmetz-Charakter für Marke/Überschriften, ruhige Sans nur für Funktionstext.

Lege die Brand-Dateien strukturiert ab: `brand/brand-guide.md`, `brand/tokens.css`, `brand/logo.svg`.

## Schritt 2: Die komplette Website

Baue mit dieser Identity die vollständige One-Page-Website. ALLE 7 Kapitel aus `brief/content.md` (Hero / Der Ort / Wir drei / Die Ernte / Das Öl / Aufenthalt & Preise / Anfrage als Demo-Formular) + Footer mit dem Disclaimer aus content.md. Die fixen Zitate wörtlich verwenden.

Technische Anforderungen an die Website (wichtig für die automatische Übernahme):

- **Bild-Slots statt Bilder:** Es existieren 323 eigene Fotos, die NACH dem Design mechanisch eingesetzt werden. Baue an den in content.md definierten Stellen deklarierte Slots: `<div class="photo-slot" data-slot="{id}">` mit festem Seitenverhältnis, gefüllt mit einer einfarbigen Fläche aus der Palette (kein Muster, kein generiertes Motiv). KEINE externen Bilder, keine Stockfotos, keine Foto-Imitationen.
- Dekorative Grafik außerhalb der Slots ausschließlich als CSS/SVG in den Markenfarben (z. B. Schattenlinien, das Siegel).
- Schriften nur via Google Fonts, immer mit Fallback-Stacks.
- Responsive (Desktop bis Mobil), Texte auf Deutsch, alle Inhalte nur aus brief/content.md.

Halte dich an die Leitplanken im Brief (nichts erfinden, verbotene Sprache beachten, Kernsatz unantastbar).

WICHTIG zum Schluss: Speichere alle Ergebnis-Dateien (brand/-Ordner + Website) direkt in DIESEM Design-System-Projekt, damit sie automatisch abgeholt werden können. Falls das nicht geht, sag es dem Nutzer — dann reicht auch der Share-Link des Designs.
