# EasyHausverwaltung

Self-hosted Web-App für Haus- und Mietverwaltung in Deutschland.

- `Research.md`: Recherche zu Funktionen, Rechtsrahmen und Markt, mit Quellen.
- `Features.md`: Liste der Funktionen mit Umsetzungsstatus.
- `Stack.md`: Software-Stack. Entschieden ist Django mit PostgreSQL.
- `Plan.md` und Ordner `plan/`: Umsetzungsplan mit Datenmodell, Sicherheitskonzept, Betrieb und Meilensteinen.

## Stand

Planungsphase. Es wird nicht programmiert, bis der Auftraggeber es ausdrücklich freigibt.

Entschieden sind 13 von 20 Punkten (22. und 23.12.2026), darunter alle, die vor dem ersten Meilenstein nötig waren: Passwortverfahren, Zusage zur Revisionssicherheit, Lizenz AGPL-3.0-only mit Ablage auf GitHub, Mindesthardware, Statusregel, Betrieb im Internet mit Domain als Regelfall, Anmelderegeln, Rollen, Notfallblatt, E-Mail und Netz, Grundannahmen des Datenmodells. Vorerst werden keine Kanzlei, Steuerberatung oder Datenschutzberatung beauftragt, und es gibt noch keinen Pilotnutzer. Die Einzelheiten und die sieben offenen Entscheidungen stehen in `plan/07-vorab-klaerungen-und-risiken.md`.

Auch die Vorab-Tests aus dem Plan sind Programmierung und beginnen erst nach ausdrücklicher Freigabe.

## Kennzeichnungsregel für `Features.md`

Nach jeder Arbeit an einer Funktion den Status in `Features.md` eintragen:

- ✅ Funktion fertiggestellt
- ⚠️ etwas an der Funktion ist unklar oder sie ist nicht vollständig fertiggestellt; kurz dazuschreiben, was offen ist
- ❌ Funktion noch nicht begonnen oder nicht bearbeitet

Eine Funktion erhält ✅, wenn der für ihre Stufe geplante Umfang abgenommen ist. Was darüber hinausgeht, wird als eigene Zeile mit ❌ abgespalten.

Neue Funktionen kommen mit ❌ in die Liste.
