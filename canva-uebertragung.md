# Übertragung nach Canva

*Stand 2026-08-09. Die Angaben zu Canvas Tarifen stammen aus Canvas eigenem Hilfsdienst, abgefragt am 2026-08-09.*

---

## Zuerst: was dein Tarif zulässt

**Brand Kits sind eine Bezahlfunktion.**

| | Canva Free | Canva Pro und höher |
|---|---|---|
| Farbpaletten | **eine**, höchstens **drei Farben** | mehrere, beliebig viele Farben |
| Farben per Hex-Code | ja | ja |
| Logo hochladen | nein | ja |
| Eigene Schriften hochladen | **nein** | ja |

Canva bietet 30 Tage Test an. Für dieses Vorhaben — Etiketten und Postkarten in der Markentypografie — ist Pro praktisch Voraussetzung, weil sonst die Schriften fehlen.

Das Brand Kit findest du auf der Canva-Startseite unter **Brand → Brand Kit**.

---

## Fall A — du hast Canva Pro

### 1. Farben eintragen

Neue Palette anlegen, Name „Villa dei Pini". Diese sechs Werte per Hex eintragen:

```
#F6F1E7    Calce — Kalkweiß, Grundfläche
#FDFBF5    Pietra — heller Stein
#26332B    Pino — Pinien-Dunkelgrün, Schrift
#6C7A4D    Oliva — Olivenblatt, Primärakzent
#BE6A3F    Terracotta — Warmakzent
#D2798B    Fico — Kaktusblüte, sehr sparsam
```

Zweite Palette „Villa dei Pini — Abstufungen", falls du sie brauchst:

```
#DDE0CE    Oliva pale — Füllflächen, Haarlinien
#3A4A3F    Pino soft — Fließtext
#EBD8C8    Terracotta pale
```

### 2. Schriften

**Prüfe zuerst Canvas eigene Schriftliste** — tippe im Schrift-Auswahlfeld eines Entwurfs `Marcellus` und `Newsreader` ein. Beides sind verbreitete Google-Schriften; wenn sie da sind, brauchst du nichts hochzuladen.

Falls nicht vorhanden, lade sie hoch. Die Dateien liegen in diesem System unter `brand/fonts/` im woff2-Format. **Canva möchte für Uploads in der Regel TTF oder OTF** — die bekommst du kostenlos direkt bei Google Fonts:

- `fonts.google.com/specimen/Marcellus` → Regular 400
- `fonts.google.com/specimen/Newsreader` → Regular 400, Italic 400, SemiBold 600

Beide stehen unter der Open Font License und dürfen kommerziell verwendet werden, auch im Druck.

Zuordnung im Brand Kit:
- **Überschriften → Marcellus**
- **Fließtext → Newsreader**

### 3. Logo hochladen

In diesem System liegen drei Fassungen:

| Datei | wofür |
|---|---|
| `brand/logo.svg` | erste Wahl — frei skalierbar, verlustfrei |
| `brand/logo-pino-3000.png` | Pinien-Grün, 3000 px, transparent |
| `brand/logo-calce-3000.png` | Kalkweiß für dunkle Flächen, 3000 px, transparent |

Nimm das SVG, wenn Canva es annimmt. Falls nicht, die PNGs — die sind mit 3000 px breit genug für jedes Druckprodukt in dieser Größenordnung.

---

## Fall B — du bleibst bei Canva Free

Du bekommst **drei Farben**. Nimm diese:

```
#26332B    Pino — trägt alle Schrift und die dunklen Flächen
#F6F1E7    Calce — die Grundfläche
#BE6A3F    Terracotta — der einzige Akzent
```

Das ist das tragfähige Minimum: dunkel, hell, ein Akzent. Die vierte Farbe, die du beim Aufrüsten zuerst ergänzen solltest, ist **Oliva `#6C7A4D`**.

Schriften kannst du nicht hochladen. Suche in Canvas Liste nach `Marcellus` und `Newsreader`. Falls beide fehlen, brauchst du Ersatz mit ähnlichem Charakter — eine ruhige Serifenschrift mit klassischen Proportionen. **Keine serifenlose Schrift für Markentexte**, das verstößt gegen eine harte Regel des Creative Briefs.

Das Logo lädst du nicht ins Brand Kit, sondern als normales Bild in den jeweiligen Entwurf hoch. Funktioniert genauso, ist nur nicht zentral hinterlegt.

---

## Was du beim Gestalten beachten musst

Diese Regeln stehen ausführlich in `brand-guide.md`. Die für Canva wichtigsten:

- **Kalkweiß dominiert.** Grob 70 % der Fläche. Terracotta ist ein Tupfer, nie eine Fläche.
- **Die Ernte-Jahreszahl ist das größte typografische Element** jedes Mediums — größer als der Name.
- **Serifenlose Schrift nur für Pflichtangaben.** Nie für Markentexte.
- **Keine Stockfotos.** Canva ist voll davon — Finger weg. Nur eigene Aufnahmen.
- **Kein Hochglanz, kein Lack, keine Folie**, keine glänzenden Effekte.
- **Keine Shop-Sprache.** Nicht „bestellen", nicht „kaufen", nicht „limitiert!".

---

## Für die Druckerei

**Farbe:** Gib die Hex-Werte weiter, zusammen mit der Angabe **ungestrichenes Papier**, und lass die Druckerei nach CMYK umrechnen. Aus Hex allein lässt sich das nicht seriös bestimmen — dasselbe Grün wirkt auf Naturpapier deutlich anders als auf gestrichenem. Für Pinien-Grün und Terracotta lohnt ein Proof auf dem echten Papier, bevor die Auflage läuft.

**Veredelung:** Der Creative Brief sieht **Blindprägung** für das Gutssiegel vor — ungestrichenes Papier, keine Folie, kein Lack. Das ist eine Markenregel, keine Geschmacksfrage. In Canva selbst lässt sich eine Prägung nicht anlegen; sie ist ein separater Schritt bei der Druckerei und braucht meist eine eigene Datei für das Prägewerkzeug.

**Auflösung:** Für Druck mindestens 300 dpi. Das Logo als SVG ist davon unabhängig, die PNGs mit 3000 px reichen bis etwa 25 cm Breite.
