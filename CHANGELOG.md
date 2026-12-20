# Changelog

Alle sichtbaren Änderungen an der Integration „ADHS Track“. Die Version steht in Home Assistant bzw. im Marketplace/HACS; die Release-Notizen auf GitHub werden aus dieser Datei erzeugt.

## [0.10.1] – 2026-12-20

### Behoben
- **Neue Aufgaben gingen mit älteren App-Versionen verloren:** Eine App ohne Unterstützung für neue Einträge hat sie verworfen, und sie verschwanden aus der Liste. Jetzt warten neue Einträge mit „⏳“, bis eine App abgleicht, die sie übernehmen kann.

## [0.10.0] – 2026-12-20

### Neu
- **Aufgaben in Home Assistant anlegen:** In der To-do-Liste „Aufgaben“ lassen sich jetzt neue Einträge hinzufügen. Sie landen in der App als Aufgabe ohne Datum und stehen bis zur Übernahme durch das iPhone mit „⏳“ in der Liste.

### Sicherheit beim Abgleich
- Jede neue Aufgabe bekommt in Home Assistant einmal eine feste ID. Wird der Auftrag erneut zugestellt oder von mehreren Geräten übernommen, entsteht trotzdem nur eine Aufgabe.

Benötigt eine aktuelle Version der App.

## [0.9.0] – 2026-11-23

### Neu
- **Listen abgleichen:** Jede Liste der App lässt sich in der App (Einstellungen › Home Assistant › „To-do-Listen abgleichen“) mit einer To-do-Liste in Home Assistant verbinden – z. B. Local To-do, Einkaufsliste oder Todoist. Neue, umbenannte, abgehakte und gelöschte Einträge gleichen sich in beide Richtungen ab, auch Notiz und Fälligkeit, soweit die Liste sie kennt.
- **Neue Liste aus der App:** Gibt es noch keine passende Liste, legt die Integration auf Wunsch eine Local-To-do-Liste mit dem gewählten Namen an.

### Sicherheit beim Abgleich
- Jede Aufgabe hat eine feste ID; gleiche Titel werden beim ersten Verbinden verknüpft statt verdoppelt.
- Bei Änderungen auf beiden Seiten gilt die jüngere – auch nach längerer Zeit ohne Verbindung.
- Erledigte Aufgaben und wiederkehrende Aufgaben werden aus Home Assistant heraus nie gelöscht; „Erledigte entfernen“ räumt nur die Liste in HA auf.

Benötigt eine aktuelle Version der App. Die bisherige Liste „Aufgaben“ bleibt unverändert.

## [0.8.1] – 2026-11-10

### Behoben
- **Koffein-Spiegel ohne Lücken:** Kann die App Apple Health gerade nicht lesen (iPhone gesperrt, Abgleich im Hintergrund, nach Mitternacht), wurde der Sensor kurz „unbekannt“ und der Verlauf hatte Lücken. Jetzt behält die Integration den letzten Wert und rechnet den Abbau durchgehend weiter.

## [0.8.0] – 2026-11-08

### Neu
- **Koffein-Spiegel:** Neuer Sensor mit dem geschätzten Koffein im Körper (mg, Halbwertszeit 5 Stunden). Er sinkt minütlich weiter, auch wenn das iPhone gerade nichts sendet; jeder neue Abgleich setzt den Wert neu.
- **Koffein heute:** Neuer Sensor mit der heutigen Koffeinmenge in mg laut Apple Health.

Benötigt eine aktuelle Version der App mit Health-Freigabe für Koffein; sonst bleiben beide Sensoren „unbekannt“.

## [0.7.0] – 2026-11-06

### Neu
- **Aufgaben ohne Datum:** Die Agenda-Karte zeigt sie am Ende in der Gruppe „Ohne Datum“ (abhakbar, Schalter `ohne_datum_ausblenden`), die To-do-Liste ohne Fälligkeit.
- **Uhrenkarte:** Die Einträge stehen jetzt nummeriert unter der Uhr – Namen sind ohne Mouseover lesbar, die Nummer am Bogen zeigt die Zuordnung.

### Geändert
- **Keine doppelten Einträge mehr:** Hat die App zu einer Aufgabe einen Kalendereintrag angelegt, erscheint nur noch die Aufgabe, mit Kalendersymbol. Damit bleibt auch kein offener Termin-Doppel stehen, wenn die Aufgabe abgehakt ist.
- **Aufgaben ohne Uhrzeit** stehen nicht mehr zur Uhrzeit des letzten Abgleichs, sondern oben wie ganztägige Termine; im Kalender ganztägig, in der To-do-Liste mit Datum ohne Uhrzeit.

Benötigt eine aktuelle Version der App; ältere Versionen funktionieren weiter wie bisher.

## [0.6.0] – 2026-11-05

### Neu
- **Eigene Farben:** In den Optionen der Integration (Einstellungen › Geräte & Dienste › ADHS Track › Konfigurieren) lässt sich für Medikamente, Aufgaben und Kalendertermine je eine eigene Farbe wählen. Sie gilt in allen Dashboard-Karten und in den Attributen der Sensoren. Ist die Farbe ausgeschaltet, gilt weiter die Farbe aus der App.

## [0.5.2] – 2026-11-05

### Behoben
- Das Logo in der Beschreibung in HACS/Marketplace wird wieder angezeigt.

## [0.5.1] – 2026-11-05

### Geändert
- **Abhaken erst nach Bestätigung durch das iPhone:** Wird eine Aufgabe in Home Assistant abgehakt, zeigt die Karte sofort eine Sanduhr („wartet auf das iPhone“). Der Haken erscheint erst, wenn die App die Änderung übernommen und bestätigt hat. Geht unterwegs etwas verloren, wird die Änderung beim nächsten Abgleich erneut übertragen.
- Erneutes Antippen der Sanduhr nimmt die Änderung zurück.
- In der To-do-Liste steht bis zur Bestätigung der Hinweis „Wird an das iPhone übertragen …“.

## [0.5.0] – 2026-11-05

### Neu
- **Kalendertermine:** Termine aus den in der App ausgewählten iOS-Kalendern erscheinen im selben Kalender wie Aufgaben und Einnahmen (heute bis +6 Tage), auch ganztägige und mehrtägige Termine. Kein zweiter Kalender mehr nötig.
- Agenda, Tagesplanung, Kalender- und Uhr-Karte zeigen die Termine in der Kalenderfarbe; neuer Schalter „Kalendertermine ausblenden“.

Benötigt eine aktuelle Version der App mit dem Bereich „Kalendertermine“.

## [0.4.1] – 2026-11-05

### Behoben
- Einnahmen und „heute“ richten sich nach der Zeitzone des iPhones. Vorher konnte eine Einnahme nahe Mitternacht keinem Termin zugeordnet werden, wenn Home Assistant in einer anderen Zeitzone lief; die Erinnerung kam dann trotzdem.

## [0.4.0] – 2026-11-05

### Neu
- **Orte-Karte:** alle offenen Aufgaben mit Ort-Erinnerung, gruppiert nach Ort und Auslöser, mit Link zur Karte, Adresse und Umkreis; abhakbar.
- Sensor „Ort-Erinnerungen“ mit der Anzahl offener Aufgaben.

## [0.3.0] – 2026-11-05

### Neu
- Ort-Erinnerungen an Aufgaben werden in Agenda, Tagesplanung, Kalender und Uhr angezeigt; im Kalender als Ort des Termins.
- Neuer Schalter „Ort-Erinnerungen ausblenden“.

## [0.2.0] – 2026-11-03

### Neu
- **Kalender-Karte:** Zeitleiste der nächsten 3 oder 7 Tage mit Aufgaben und Einnahmen.
- Erledigte Aufgaben bzw. eingenommene Medikamente lassen sich in den Karten ausblenden.

### Geändert
- Alle Karten-Schalter heißen „… ausblenden“ und sind standardmäßig aus; ältere Einstellungen werden übernommen.

## [0.1.0] – 2026-11-03

### Neu
- Erste Version: Empfang der Daten aus der iOS-App per Webhook (lokal, ohne Cloud).
- Sensoren für Körperwerte, Journal, Aufgaben, Inbox, Medikamente und Training.
- To-do-Liste (abhakbar) und Kalender mit Aufgaben und Einnahmen.
- Ereignisse für Medikamenten-Erinnerungen, Einnahmen und Trainingszonen.
- Dienste „Einnahme erfassen“ und „Aufgabe erledigen“.
- Einrichtung per Kopplungslink und Dashboard-Karten (Agenda, Tagesplanung, Uhr, Inbox, Recovery, Strain, Medikamente).
