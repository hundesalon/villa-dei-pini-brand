# Villa dei Pini — Brand Guide
*Ausführung der Session-Entscheidungen (villa-dei-pini-olivenoel, 2026-07-12). Richtung stand fest — dieses Dokument legt die Ausführung ab.*

## Zeichen: das Gutssiegel

`brand/logo.svg` — zwei verschränkte Pinienkronen über einer durchgehenden Schattenlinie (Grundlinie).

- Zwei Schirmkronen auf verschiedener Höhe, die Stämme kreuzen sich („verschränkt").
- Die Schattenlinie läuft als durchgehende Grundlinie unter den Bäumen — *l'ombra lunga*. Kein umschließender Kreis.
- **Einfarbig.** Farbe via `currentColor` — Pinien-Grün auf Kalkweiß ist der Normalfall, Kalkweiß auf Pinien-Grün die Umkehrung. Nie zweifarbig, nie mit Verlauf.
- Prägefähig: nur Flächen und Linien ≥ 1.6 Einheiten (bei 100er-ViewBox), keine Negativ-Tricks. Funktioniert als Blindprägung, Stempel und Favicon (getestet bis 24 px).
- Kein Claim im Zeichen, kein „seit". Die Ernte-Jahreszahl ist die einzige Zeitangabe der Marke — sie steht neben dem Siegel, nie darin.

**Wortmarke** (separat, nie ins Siegel eingebaut):
Marcellus, gesperrt (letter-spacing ~0.12em), Versalien:
`VILLA DEI PINI` — darunter kleiner: `CEGLIE MESSAPICA`

## Farben — Kalk, Pinie, Öl

| Rolle | Name | Hex | Verwendung |
|---|---|---|---|
| Grund (dominant) | Kalkweiß | `#F4F1EA` | Hintergrund fast überall — die Marke ist hell |
| Zeichen & Text | Pinien-Grün | `#2B3D31` | Siegel, Überschriften, Fließtext, dunkle Kapitel-Flächen |
| Akzent (schmal) | Öl-Gold | `#B4923E` | **Nur Linien, Ziffern-Details, kleine Worte („raccolto con noi"). Nie flächig, nie als Hintergrund, nie für lange Texte.** |
| Funktion 1 | Stein | `#6E6A5F` | Sekundärtext, Bildunterschriften, Formular-Labels |
| Funktion 2 | Schatten | `#E2DDD0` | Hairlines, ruhige Flächen, Interims-Füllung der Bild-Slots |

Keine weiteren Farben. Kein Rot, kein reines Weiß/Schwarz.

## Typografie (Google Fonts)

| Rolle | Font | Fallback | Einsatz |
|---|---|---|---|
| Antiqua (Steinmetz) | **Marcellus** (400) | Palatino, Georgia, serif | Wortmarke, Überschriften, die Jahreszahl, die Zahlenreihe |
| Textantiqua | **EB Garamond** (400/500, Kursiv) | Garamond, serif | Fließtext, Zitate |
| Sans (ruhig) | **Work Sans** (400/500) | Helvetica, Arial | **Nur Funktionstext:** Labels, Formulare, Tabellen, Fußnoten, Slot-Beschriftung |

Marcellus trägt den inschriftlichen Charakter (Trajan-Verwandtschaft) und wird nie fett gesetzt — Größe statt Gewicht. Die Jahreszahl ist das größte typografische Element eines Mediums (*Die Zahl als Bild*), gesetzt in Marcellus, Ziffern ggf. mit Öl-Gold-Detail.

## Die vier Säulen in der Anwendung

1. **Stein & Prägung** — Relief statt Farbe: Hairlines, viel Fläche, keine Schatten/Glanz-Effekte, ungestrichenes Papier (digital: Kalkweiß statt reinem Weiß).
2. **Die Zahl als Bild** — Jahreszahl groß statt Claim; die Zahlenreihe „100 Bäume. 2 Pinien. 1 Haus. Max. 6 Gäste. Ein Jahrgang, handnummeriert." als wiederkehrende Belegzeile; Handnummerierung („Flasche 34 von 180").
3. **Kalk, Pinie, Öl** — Farbrollen wie oben; Gold bleibt schmal.
4. **Zwei Zustände** — jedes Medium existiert in Erntejahr- und Still-Zustand, gleichwertig gestaltet. Der Still-Zustand nutzt dieselben Mittel, nur ohne Jahrgangs-/Flaschenangaben: „Ein stilles Jahr ist kein verlorenes Jahr — es ist der Beweis, dass die anderen echt waren."

## Sprache

- Kernsatz (fix, unantastbar): „Dieses Öl kann man nicht kaufen. Man muss uns kennen."
- Du-Form für Menschen, die da waren; Sie-Form für den Kreis. Beides gleichwertig warm.
- Verboten: Shop-Sprache, Superlative, Luxus-Vokabular, Dramatisierung der Knappheit.

## Dateien

- `brand/logo.svg` — Gutssiegel (currentColor)
- `brand/tokens.css` — Farb-, Font- und Maß-Variablen (`--vdp-*`)
