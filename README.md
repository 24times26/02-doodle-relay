# ✏️ Doodle Relay

**Tür 2** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Mittwoch, 2. Dezember 2026 · Minigame

> Satz, Zeichnung, Satz: Das Handy wandert im Kreis, am Ende kommt die ganze Kette raus.

## MVP / PoC

- [ ] 3–8 Spieler, Namen eingeben
- [ ] Zug 1: Satz tippen; dann abwechselnd zeichnen und beschreiben
- [ ] Immer nur der letzte Schritt ist sichtbar
- [ ] Canvas mit 3 Farben, Radierer, Undo
- [ ] 60 s pro Zug, Auflösung: ganze Kette zum Durchscrollen

**Fertig, wenn** Vier Personen spielen eine Runde auf einem Handy durch.

## Optionale Ziel-Funktionen

- [ ] Mehrere Ketten parallel (jeder startet eine)
- [ ] Kette als Bild exportieren
- [ ] Start-Sätze mit Weihnachts- und Schweiz-Bezug
- [ ] Modus «nur Emojis»

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web
- Ähnlichster bekannter Titel: 90% Gartic Phone

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e):
- Aktive Prompting-Zeit:
- Von Hand korrigiert:
- Bester Prompt:
- Design von Tür 4 (Leave Now) und Tür 1 (Trocken-Fenster) übernommen: Zustandsfarbe über die ganze Fläche (die Uhr wird lauter: Papier → Kobalt → Messing → Zinnober → Rot), Uhr in Zuricc Display mit drehendem Rauten-Doppelpunkt, dicke Linien, Aktionen unten, Schrift Zuricc (SIL OFL, `fonts/`). Radierer malt jetzt mit Papierfarbe (vorher schwarze Löcher im JPEG)
- Link: https://24times26.github.io/02-doodle-relay/
