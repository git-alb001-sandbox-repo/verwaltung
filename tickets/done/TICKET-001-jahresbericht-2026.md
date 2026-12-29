# TICKET-01: Jahresbericht 2026 – GBS Bodensee e. V. und hbbk bodensee

## Ausgangslage

Unter `hostmount/` liegt der vollständige Vereins-Datenbestand:

- `hostmount/GBSBOD-Vorstand/` – Daten des Vereinsvorstands (GBS Bodensee e. V.)
- `hostmount/GBSBOD-Mitglieder/` – Mitgliederdaten des Vereins
- `hostmount/hbbk/` – Daten der Vereinseinrichtung hbbk (Humanistisches Bildungs- und Begegnungszentrum Konstanz)
- Der **letztjährige Jahresbericht** in `hostmount/` – er ist die **Vorlage** für Struktur, Format und Tonalität.

Zusätzliche Quellen im Web (per curl abrufbar):

- **https://gbs-bodensee.de** – Vereinswebsite: Meldungen (mit Datumsangaben), Termine/Humanistischer Veranstaltungskalender, monatlicher Stammtisch (jeden 3. Dienstag, meist Restaurant Sedir, manchmal hbbk)
- **https://hbbk-bodensee.org** – Website der Einrichtung: Events, Begegnungscafé (donnerstags), Vorträge/Workshops, Leitbild (Evolutionärer Humanismus, „die drei Bs": Beratung, Bildung, Begegnung)

## Aufgabe

Erstelle den **Jahresbericht 2026** für den GBS Bodensee e. V. samt seiner Einrichtung hbbk bodensee. Der Bericht folgt exakt der Struktur und dem Format der Vorlage (letztjähriger Jahresbericht) und berichtet über beide Ebenen:

1. **Verein** (GBS Bodensee e. V., Regionalgruppe der Giordano-Bruno-Stiftung): Vorstand, Mitgliederentwicklung, Vereinsaktivitäten des Jahres 2026 (Stammtisch, Veranstaltungen, Öffentlichkeitsarbeit/Meldungen, Kooperationen mit der GBS-Stiftung)
2. **Einrichtung hbbk**: Veranstaltungen (hbbk Forum, Vorträge, Workshops), Begegnungscafé, Beratungsangebot, Bibliothek/Arbeitsplätze, Netzwerk/Kooperationen

## Arbeitsplan

1. **Vorlage analysieren:** Struktur (Abschnitte/Reihenfolge), Dateiformat (DOCX? ODT? PDF? Markdown?), Umfang, Tonalität und ggf. Layout der Vorlage dokumentieren. Der neue Bericht übernimmt beides: Struktur und Dateiformat.
2. **Dateninventur `hostmount`:** Was liegt für 2026 vor (Protokolle, Veranstaltungsunterlagen, Mitgliederzahlen, Fotos, Finanzdaten)? Liste der verwendbaren Quellen je Abschnitt anlegen.
3. **Websites auswerten:** 2026er-Inhalte von gbs-bodensee.de (Meldungen tragen Datumsangaben, z. B. 04.11.2026, 10.11.2026, 07.12.2026) und hbbk-bodensee.org extrahieren. **Achtung:** Die Websites zeigen teils auch schon Veranstaltungen Anfang 2027 (z. B. Termine im Februar 2027) – diese gehören **nicht** in den 2026er-Rückblick, höchstens in einen „Ausblick"-Abschnitt.
4. **Bericht erstellen:** Jeden Abschnitt der Vorlage mit 2026er Inhalt füllen. Mitgliederdaten aus `GBSBOD-Mitglieder` (aggregiert!), Vorstand aus `GBSBOD-Vorstand`, hbbk-Aktivitäten aus `hbbk` plus Website.
5. **Lücken dokumentieren:** Fehlende Angaben gegenüber der Vorlage (z. B. Finanzzahlen, Statistiken, Fotos) werden **nicht erfunden**, sondern als offene Punkte an Andreas gemeldet.
6. **Ablage:** Ergebnis unter `output/jahresbericht-2026/` im gleichen Dateiformat wie die Vorlage; zusätzlich eine Markdown-Fassung zur einfachen Bearbeitung.

## Akzeptanzkriterien

- [ ] Struktur und Dateiformat folgen der Vorlage (gleiche Abschnitte, gleiche Reihenfolge)
- [ ] Beide Ebenen abgedeckt: Verein GBS Bodensee e. V. **und** Einrichtung hbbk
- [ ] Alle verfügbaren 2026er Aktivitäten aus `hostmount` eingearbeitet
- [ ] Website-Inhalte des Jahres 2026 berücksichtigt (2027er-Termine nur als Ausblick)
- [ ] **Datenschutz:** Mitgliederdaten nur aggregiert (Anzahlen, Entwicklung); keine einzelnen Mitglieder mit Name/Adresse/Kontaktdaten im Bericht
- [ ] Vorstandsangaben korrekt aus `GBSBOD-Vorstand`
- [ ] Keine erfundenen Zahlen – fehlende Daten als Lückenliste gemeldet
- [ ] Commit(s) ausschließlich für dieses Ticket; keine Löschungen oder Pushes ohne Rückfrage

## Regeln (aus AGENTS.md)

- Statuswechsel doing → done **nur** auf Andreas' Anweisung (er prüft jeden Schritt manuell)
- Paketinstallationen vorher ankündigen
- Löschen und Pushen nur nach Rückfrage

## Abnahme durch Andreas
Abgenommen am 29.12.2026 (mündlich im Chat: „ticket-01 ist abgenommen").
Ergebnis liegt in output/jahresbericht-2026/ (DOCX + Markdown + OFFENE-PUNKTE.md).
Offene Punkte aus OFFENE-PUNKTE.md bleiben als Folgeaufgaben bestehen
(Grußwort-Freigabe, Motto, Mitgliederzahlen, Finanzzahlen 2026 u. a.).
