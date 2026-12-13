# Website-Inhalte — Villa dei Pini (One-Pager, 7 Kapitel)
*Alle Texte stammen aus der abgeschlossenen Brand-Session. Fixe Zitate wörtlich übernehmen. Sprache: Deutsch.*

## Kapitel 1 — Hero

- **Kernsatz (H1, wörtlich):** „Dieses Öl kann man nicht kaufen. Man muss uns kennen."
- **Subline:** „Oder uns kennenlernen — zum Beispiel unter zwei Pinien in Ceglie Messapica."
- **Zahlenreihe (Belegzeile):** „100 Bäume. 2 Pinien. 1 Haus. Max. 6 Gäste. Ein Jahrgang, handnummeriert."
- Bild-Slot: `hero` — die zwei Pinien (Foto existiert).

## Kapitel 2 — Der Ort

Eine Campagnia bei Ceglie Messapica, Apulien. Die Villa (120 qm) besteht aus einem alten Trullo und einer neueren Lamia: 3 Schlafzimmer, 2 Bäder, Wohnzimmer, Küche, Outdoorküche, großer Pool im Garten. Drumherum: 100 Olivenbäume, rund 30 Fruchtbäume — und zwei riesige Pinien, die alles überragen und dem Ort den Namen geben. Ruhige Faktenliste, kein Feature-Grid.
Bild-Slots: `ort-1` (Trullo/Fassade), `ort-2` (Terrasse Abendlicht), `ort-3` (Innenraum).

## Kapitel 3 — Wir drei

Meine Frau, ihr Bruder und ich haben uns vor drei Jahren einen Traum erfüllt und diese Campagnia gekauft. Drei Jahre Arbeit später ist daraus ein Paradies geworden — Stein für Stein, Baum für Baum. Wir vermieten die Villa und stellen unser eigenes Olivenöl her. Wer kommt, spürt: Hier wurde geliebt, bevor er ankam. Persönliche Tonalität, „wir drei", keine Nachnamen nötig.
Bild-Slot: `wir-drei` (die Familie bei der Arbeit am Ort).

## Kapitel 4 — Die Ernte

Die Ernte wird als **ein einziger Tag** erzählt (Dramaturgie: Morgenlicht → Netze → Hände → die erste Olive → Abendschatten). Kein Prozessdiagramm. Fakten: Handlese im Oktober/November, Netze unter den Bäumen, Pressung beim Frantoio in der Umgebung. Gäste können bei der Ernte dabei sein — als 2-Tage-Modul, wenn der Termin steht („Wir rufen an, wenn der Frantoio den Termin gibt"). Wer miterntet, dessen Flasche trägt den Vermerk **„raccolto con noi"**.
Bild-Slots: `ernte-1` (Netz/Leiter), `ernte-2` (Hände/Olive-Makro), `ernte-3` (Detail). Echte Erntefotos von 2025 existieren.

## Kapitel 5 — Das Öl

- **Grundsatz (wörtlich):** „Hundert Bäume geben, was ein Jahr erlaubt. Manche Jahre sind großzügig, manche karg, manche still. Wir füllen ab, was da ist — und zählen jede Flasche."
- Jede Flasche ist handnummeriert („Flasche 34 von 180") und trägt die Jahreszahl der Ernte.
- **Der Erntebrief:** Wer einmal Gast war oder zum Kreis gehört, bekommt einmal im Jahr — nach der Ernte — einen Brief: „Niemand fragt an, alle werden gefragt." 14 Tage Antwortfenster. Der Brief kommt auch in einem stillen Jahr, wenn die Bäume geruht haben.
- **Jahrgangszeile (jährlich aktualisierbar, als eigenes Element):** „Jahrgang 2026: … Flaschen."
- **Aktiver Pfad statt Sackgasse (wörtlich als Abschluss):** „Der Weg zur Flasche: hier wohnen oder mit ernten."
Bild-Slots: `oel-1` (Olive-Makro in Hand — existiert), `oel-2` (Öl/Flasche — Platzhalterfähig, Foto folgt nach Etikettdruck).

## Kapitel 6 — Aufenthalt & Preise

- Drei Saisonzeilen als ruhige Tabelle (Zahlen sind **Platzhalter**, Validierung läuft): Nebensaison ab 190 €/Nacht — Hochsaison (Juli/August) bis 290 €/Nacht, Mindestaufenthalt 4 Nächte, Hochsaison Samstag–Samstag.
- Hinweis: „Direktanfrage: beste Konditionen — und Ihre Jahrgangsflasche gehört zum Aufenthalt, wenn das Jahr eine gegeben hat."
- Max. 6 Gäste. Keine Buchungsmaschine — Anfrage genügt.
Bild-Slot: `aufenthalt` (Terrasse/Innenraum; Pool nie als Hauptmotiv).

## Kapitel 7 — Anfrage

- Demo-Formular: Name, E-Mail, Wunschzeitraum, Alternativzeitraum (Pflichtfeld), Nachricht.
- Zusage: „Wir drei antworten selbst — innerhalb eines Tages." (Zur Erntezeit: „Wir stehen in den Netzen — Antwort binnen 48 Stunden.")
- Alternativ-Handlung, wenn belegt: „Diese Wochen sind vergeben — der Erntebrief sagt Ihnen, wenn Termine frei werden." + E-Mail-Feld (Erntebrief-Eintrag, Double-Opt-in-Hinweis).

## Footer

- Zahlenreihe wiederholen. Ort: Ceglie Messapica, Puglia.
- Platzhalter-Links: Impressum, Datenschutz, Widerruf (Pflichtseiten, kommen bei der Umsetzung).
- **Pflicht-Disclaimer (wörtlich):** „Konzept-Demo — erstellt aus einer Brand-Brainstorming-Session. Keine echte Website."

## Bild-Slot-Verzeichnis (für alle Kapitel)

Es existieren 323 eigene Fotos (kuratiert, Foto-Audit bestanden). Die Website-Gestaltung soll **deklarierte Bild-Slots** verwenden: je Slot ein `<div>` mit Klasse `photo-slot`, `data-slot="{id}"` (IDs oben), einem Seitenverhältnis und einer einfarbigen Fläche aus der Palette als Interims-Füllung. Die echten Fotos werden nach dem Design-Handover mechanisch eingesetzt. KEINE externen Bilder, KEINE Stockfotos, KEINE generierten Bildmotive an diesen Stellen.
