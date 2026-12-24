# Umsetzungsplan

Stand: 23.12.2026 · Status: Planung. Es wird noch nichts programmiert.

## Worum es geht

Geplant ist eine Web-App für Haus- und Mietverwaltung in Deutschland, die der Betreiber auf einem eigenen Gerät laufen lässt. Sie wird mit Django auf PostgreSQL gebaut; die Begründung steht in [Stack.md](Stack.md). Dieser Plan beschreibt, wie Stufe 1 aus [Features.md](Features.md) und die Vorgaben für Plattform und Sicherheit umgesetzt werden sollen. Stufe 2 und 3 sind nur so weit geplant, dass keine Sackgassen entstehen.

Der Plan ist das Ergebnis einer Planungsrunde mit fünf Fachplanern und einem Planer für die Reihenfolge. Am 22. und 23.12.2026 hast du 13 von 20 Entscheidungen getroffen, darunter alle, die vor dem ersten Meilenstein nötig waren; sie sind eingearbeitet. Gebaut, ausgeführt oder gemessen wurde nichts.

## Aufbau des Plans

| Dokument | Inhalt |
|---|---|
| [01 Architektur und Datenmodell](plan/01-architektur-und-datenmodell.md) | Aufteilung der App in 20 Teile, die rund 70 Fachobjekte mit ihren Regeln, die Grundsatzentscheidungen |
| [02 Änderungshistorie und Revisionssicherheit](plan/02-aenderungshistorie-und-revisionssicherheit.md) | Wie jede Änderung erfasst wird, Prüfkette, Rollentrennung, Löschung nach Fristablauf, Grenzen |
| [03 Anmeldung, Rechte und Kryptografie](plan/03-anmeldung-rechte-kryptografie.md) | Passwortspeicherung, zweiter Faktor, Sitzungen, Rollen, Verschlüsselung, Schlüsselverwaltung |
| [04 Betrieb, Backup und Wiederherstellung](plan/04-betrieb-backup-wiederherstellung.md) | Auslieferung, Ressourcen, Einrichtung, Backup, Wiederherstellung, Updates, Betreiberpflichten |
| [05 Fachbausteine und Dateiformate](plan/05-fachbausteine-und-dateiformate.md) | Bankdateien, Zahlungsabgleich, PDF, Vorlagen, Vertragstexte, Regelwerk für Rechtsparameter |
| [06 Meilensteine](plan/06-meilensteine.md) | Phase 0, die 17 Meilensteine mit Abnahmekriterien, Teststrategie, Fertig-Definition |
| [07 Vorab-Klärungen und Risiken](plan/07-vorab-klaerungen-und-risiken.md) | 20 Entscheidungen (13 gefallen, 7 offen), was ohne Fachleute ungeprüft bleibt, 12 Vorab-Tests, Risiken |

## Die wichtigsten Festlegungen

### Technik

- **Versionen:** Entwicklung auf Django 6.1 und Python 3.14, Version 1.0 erscheint auf Django 6.2 LTS, das für April 2027 erwartet wird. PostgreSQL 18, Version 19 wird mitgetestet.
- **Dienste:** Datenbank, Web-Dienst und Hintergrunddienst laufen dauerhaft, dazu im Regelfall Caddy für das Zertifikat (abgeschaltet nur hinter einem vorhandenen Proxy oder VPN). Migrationen laufen als getrennter Einmal-Lauf mit eigener Datenbankrolle.
- **Auslieferung:** in Version 1.0 nur über Docker Compose. Minimum sind 2 GB RAM, empfohlen 4 GB (am 22.12.2026 zugestimmt). Verbindlich wird das Minimum erst nach einer Messung.
- **Erreichbarkeit:** Regelfall ist der Betrieb im Internet mit eigener Domain und automatischem Zertifikat (am 23.12.2026 entschieden). Nur dieser Weg wird in Version 1.0 geprüft; Heimnetz und VPN bleiben wählbar und dokumentiert.
- **Lizenz:** quelloffen unter der AGPL, nur in Version 3 (AGPL-3.0-only). Der Quelltext liegt später im bestehenden Repository auf GitHub, die Images in der Registry von GitHub; veröffentlicht ist noch nichts. Jede Seite zeigt einen Link zum Quelltext. Die geplanten Bibliotheken sind nach dem Recherchestand mit der Lizenz vereinbar.

### Fachmodell

- **Ein Journal in doppelter Buchführung von Anfang an.** Die einfache Einnahmen-Ausgaben-Sicht für Privatvermieter, die Anlage V und später die WEG-Abrechnung werden aus denselben Buchungen abgeleitet. Im Modus „einfach“ bleibt der Kontenplan unsichtbar; im Modus „doppelt“ ist er sichtbar und änderbar.
- **Das Mieterkonto ist ein Personenkonto in der Buchhaltung**, kein eigener Datenbestand. Der Buchhaltungskern kennt keine Mietverträge und trägt deshalb später auch Eigentümer- und Hausgeldkonten.
- **Buchungen sind ab dem Speichern unveränderbar.** Korrigiert wird per Storno. Davor liegt eine frei bearbeitbare Vorerfassung.
- **Eigener Kontenplan:** Der Kontenplan ist frei, damit du den Kontenplan deines Steuerberaters verwenden kannst. Die App bucht auf feste Kontenrollen, denen du Konten zuordnest, und liefert einen eigenen, ungeprüften Vorschlag mit. Die DATEV-Kontenrahmen werden nicht mitgeliefert, weil die Rechtslage dazu offen ist.
- **Ein Vertragsmodell für alle Vertragsarten:** Wohnraum, Untermiete mit Bezug zum Hauptmietvertrag, Garage und Stellplatz als eigener Vertrag oder als Bestandteil des Wohnungsmietvertrags.
- **Bearbeitbare Vertragsvorlagen** mit Platzhaltern wie `[Mieter]`. Die mitgelieferten Mustertexte sind als ungeprüft gekennzeichnet; ein Vertrag entsteht nur aus einer eigenen, von dir freigegebenen Vorlage, zum Beispiel aus einem Mustertext, den du mit Bestätigung des Hinweises als eigene Vorlage übernommen hast.
- **Rechtsparameter als Daten mit Gültigkeitszeitraum**, nicht im Programmcode: Fristen, Kappungsgrenzen, Zinssätze, CO2-Stufen, Indexwerte.
- **Der Mandant steht ab der ersten Datenbankversion in allen Fachtabellen, der Buchungskreis in allen Finanztabellen**, auch wenn Stufe 1 je genau einen anlegt.

### Sicherheit

- **Passwörter:** Argon2id mit eigenem Salt je Passwort und einem geheimen Zusatzschlüssel außerhalb der Datenbank (am 22.12.2026 zugestimmt).
- **Zweiter Faktor für alle internen Nutzer Pflicht**, mit Passkeys als empfohlenem Verfahren und Einmalcodes als Rückfall. Passwörter haben mindestens 12 Zeichen, Fehlversuche werden gedrosselt statt das Konto zu sperren, und eine Sitzung endet nach 30 Minuten ohne Aktivität (am 23.12.2026 zugestimmt).
- **Änderungshistorie in der Datenbank selbst:** Auslöser schreiben jede Änderung in ein Journal, das das Programm lesen, aber nicht ändern kann. Ohne Kontext, also ohne die Angabe, wer handelt (angemeldeter Nutzer, benannter Systemauftrag des Hintergrunddienstes oder der Akteur „Anmeldung“), bricht jeder Schreibvorgang des Programms ab; Migrationen unter der Eigentümerrolle sind erlaubt und werden gekennzeichnet. Das ist ein Eigenbau, weil keine der vier geprüften Bibliotheken genügt.
- **Prüfkette mit signierten Prüfpunkten**, die das Gerät verlassen. Ein Prüfprogramm auf einem zweiten Gerät erkennt nachträgliche Änderungen.
- **Zugesagt wird Erkennung, nicht Verhinderung** (am 22.12.2026 zugestimmt). Wer vollen Zugriff auf den Server hat, kann die Historie fälschen; das fällt nur auf, wenn Prüfpunkte vorher ausgelagert wurden.

### Betrieb

- **Einrichtung über einen Befehl**, der alle Schlüssel erzeugt und ein verschlüsseltes Schlüsselpaket samt Notfallblatt ausgibt. Ohne dieses Paket sind nach einem Geräteverlust Backups und verschlüsselte Felder verloren.
- **Backup verschlüsselt an zwei Ziele.** Das zweite ist ein Gerät, das nur neue Daten annimmt.
- **Monatlicher automatischer Wiederherstellungstest**, Wiederherstellung auf einem leeren Gerät mit einem Befehl.
- **Der Wechsel der PostgreSQL-Hauptversion** ist ein geführter Befehl und gehört zum Lieferumfang.

## Reihenfolge

Vor dem ersten Meilenstein liegt eine Phase 0: Entscheidungen, Testmaterial und Vorab-Tests. Die Entscheidungen dafür sind gefallen. Die Vorab-Tests sind Wegwerf-Prototypen, also schon Programmierung, und beginnen erst, wenn du sie freigibst. Danach folgen 17 Meilensteine in fester Reihenfolge. Der Plan nennt keine Kalenderdaten und keinen Aufwand in Tagen; die Größen sind relative Schätzungen.

Die ersten vier Meilensteine bauen die Plattform. Das ist nach Schätzung grob ein Drittel des Gesamtumfangs und folgt aus deinen Vorgaben, denn Rollentrennung und Änderungshistorie lassen sich nachträglich nicht sauber einziehen.

| Nr. | Meilenstein | Größe | Funktionen aus `Features.md` |
|---|---|---|---|
| M1 | Grundgerüst, Rollentrennung und Anmeldung | groß | Passwortspeicherung mit eigenem Salt je Nutzer; Zwei-Faktor-Anmeldung |
| M2 | Änderungshistorie | sehr groß | Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar |
| M3 | Prüfpunkte, Prüfung vom zweiten Gerät, Dokumentenarchiv | groß | Revisionssichere Speicherung |
| M4 | Backup, Wiederherstellung und Einrichtungsassistent | groß | Revisionssichere Backups mit Wiederherstellung |
| M5 | Stammdaten und Akten | groß | Hierarchische Objektstruktur; Stellplätze und Garagen als eigene Einheiten; Flächenverwaltung mit Flächenarten und Historie; Zentrale Kontaktverwaltung mit Rollen; Zählerverwaltung mit Ablesehistorie; Strukturierte Dokumentenablage |
| M6 | Vertragsakte | mittel | Mietvertragsakte mit Konditionshistorie; Staffelmiete |
| M7 | Vorlagen, PDF und Vertragserstellung | sehr groß | Vorlagen und Serienbriefe; Mietvertrag aus Vorlagen erstellen; Untermietvertrag erstellen; Garagen- und Stellplatzvertrag erstellen; Bearbeitbare Vertragsvorlagen mit Platzhaltern und Mustertexten; Kündigungserfassung mit Fristberechnung; Indexmiete |
| M8 | Buchhaltungskern, Sollstellung und Mieterkonto | sehr groß | Buchführungsart je Buchungskreis; Eigener Kontenplan und eigenes Buchungsschema je Buchungskreis; Automatische Sollstellung; Mieterkonto mit Verrechnungslogik; Offene-Posten-Verwaltung |
| M9 | Kaution und Mahnung | mittel | Kautionsverwaltung; Mahnung aus dem Mieterkonto |
| M10 | Kontoauszug-Import und Zahlungsabgleich | groß | Bankanbindung und Umsatzabruf; Automatischer Zahlungsabgleich |
| M11 | Datenübernahme, Vollexport und Löschkonzept | groß | Import von Stammdaten und Buchungen; Vollständiger Export und Anbieterwechsel; Löschkonzept mit Fristen und Sperrung |
| M12 | Kostenbelege, Anlage V und Berichte | groß | Eingangsrechnungsbuch mit Umlagezuordnung; Kostenartenkatalog nach § 2 BetrKV; Anlage-V-Auswertung je Objekt; Standardberichte und Eigentümer-Reporting |
| M13 | Betriebskostenabrechnung: Rechenkern | groß | Umlagevereinbarung je Mietvertrag; Konfigurierbare Umlageschlüssel; Periodengerechte Abgrenzung; Taggenaue Abrechnung bei Mieterwechsel; Leerstand als eigene Abrechnungspartei |
| M14 | Abrechnung freigeben, Dokument, Frist und Versand | mittel | Abrechnungsdokument mit Mindestangaben; Überwachung der Abrechnungsfrist; Versand mit Zugangsdokumentation |
| M15 | Heizkosten: Übernahme vom Messdienst, § 6a und CO2 | mittel | Pflichtangaben nach § 6a HeizkostenV; CO2-Kostenaufteilung |
| M16 | Eigene Heizkostenberechnung | groß | Heizkostenabrechnung |
| M17 | Auslieferung 1.0 | groß | Self-Hosted-Betrieb mit geringem Ressourcenbedarf |

Alle 48 Funktionen aus Stufe 1 und den Plattformvorgaben sind genau einem Meilenstein zugeordnet. Drei Zwischenstände werden eigens abgenommen: die Plattform-Abnahme nach M4 (mit Testdaten, noch ohne Fachfunktionen), ein Abnahmestand für die Mietenbuchhaltung nach M11 und einer für die Betriebskostenabrechnung nach M14. Weil es noch keinen Pilotnutzer gibt, laufen auch diese beiden mit Beispieldaten; mit echten Daten werden sie wiederholt, sobald jemand zugesagt hat.

Bei mehreren Funktionen schneidet der Plan Stufe 1 enger, als der Name in `Features.md` vermuten lässt:

- **Bankanbindung:** nur Import von Kontoauszügen als Datei, kein direkter Abruf bei der Bank.
- **Versand:** nur Druck und Brief.
- **Berichte:** als PDF und CSV, kein Excel-Format.
- **Import:** nur aus CSV.
- **Vertragserstellung:** ohne Gewerbe- und Zeitmietverträge.

Solche Funktionen werden nach der Abnahme als fertig gekennzeichnet, und der Rest wird als eigene, noch nicht begonnene Zeile abgespalten (am 22.12.2026 entschieden).

## Was vor dem ersten Meilenstein gebraucht wird

### Entschieden am 22. und 23.12.2026

1. **Passwortverfahren:** Argon2id mit Salt je Passwort und Pepper gilt als Umsetzung der Vorgabe „Post-Quantum-Hashes“.
2. **Zusage zur Revisionssicherheit:** „manipulationserkennende, nur anfügbare Historie; unterstützt GoBD-konformen Betrieb“, nicht „unveränderbar“ oder „zertifiziert“.
3. **Lizenz:** quelloffen unter der AGPL, nur in Version 3; Quelltext und Images liegen später auf GitHub.
4. **Fachleute:** Vorerst wird niemand beauftragt. Verträge entstehen aus bearbeitbaren Vorlagen mit ungeprüften Mustertexten, und der Kontenplan ist frei.
5. **Statusregel für `Features.md`:** Eine Funktion gilt als fertig, wenn der Umfang von Stufe 1 abgenommen ist; der Rest wird abgespalten.
6. **Pilotnutzer:** Es gibt noch keinen.
7. **Mindesthardware:** 2 GB RAM und Docker Compose als einziger Weg in Version 1.0.
8. **Erreichbarkeit:** Regelfall ist der Betrieb im Internet mit eigener Domain.
9. **Anmelderegeln:** wie vorgeschlagen (12 Zeichen, zweiter Faktor Pflicht, Drosselung statt Kontosperre, Sitzung höchstens 12 Stunden).
10. **Rollen:** vier feste Rollen; der Administrator hat von sich aus keine Fachrechte; die Änderungshistorie sieht nur, wer das Recht dafür hat.
11. **Notfallblatt:** Die Einrichtung geht erst weiter, wenn das Notfallblatt mit den Schlüsseln bestätigt ist.
12. **E-Mail und Netz:** Ein Mailserver bleibt freiwillig; Online-Abfragen sind aus und lassen sich einschalten.
13. **Grundannahmen:** ein Eigentümer je Installation in Stufe 1, Kalenderjahr, nur Euro, deutsche Fachbegriffe im Code.

Die Punkte 1 bis 7 stammen vom 22.12.2026, die Punkte 8 bis 13 sowie Lizenzvariante und Ablage vom 23.12.2026. Zwei Entscheidungen weichen von der Empfehlung ab, und beide haben eine Folge:

- **Betrieb im Internet statt Heimnetz oder VPN.** Die Anmeldeseite ist für jeden erreichbar. Fehler in Anmeldung und Websicherheit und verspätete Updates wiegen damit schwerer. Der Plan verlangt den zweiten Faktor für alle, drosselt Fehlversuche je Konto und je IP-Adresse und zeigt ohne Anmeldung keine Version an. Ein Gerät zu Hause braucht für diesen Weg eine Portfreigabe am Router und einen Anschluss mit eigener öffentlicher Adresse; sonst liegt ein gemieteter Server nahe. Untersucht ist das nicht.
- **AGPL nur in Version 3 statt „Version 3 oder später“.** Eine spätere Umstellung der Lizenz braucht die Zustimmung aller, die Code beigetragen haben, oder eine Beitragsvereinbarung. Solange nur du Rechte am Code hältst, kannst du sie selbst ändern.

### Noch offen

Dokument 07 führt sieben weitere Entscheidungen (Nr. 14 bis 20), jeweils mit Empfehlung und der Folge, wenn anders entschieden wird. Keine davon ist vor dem ersten Meilenstein nötig.

| Wann | Was |
|---|---|
| Vor den Meilensteinen 2 bis 4 | Protokollierung, Fristen und Löschläufe (Nr. 14); externes Backup-Ziel (Nr. 15) |
| Vor Meilenstein 7 | Lizenz der Mustertexte; wer sie schreibt und ob dabei KI-Hilfe zulässig ist |
| Vor den Meilensteinen 7, 8, 9 und 13 | Buchungsgrundsätze (Nr. 16); ob Kautionsraten vor der Zahlung gebucht werden; Rechenregeln der Abrechnung (Nr. 17); fachliche Vereinfachungen (Nr. 18) |
| Vor der ersten Veröffentlichung | Regel für Beiträge Dritter; wer als Hersteller auftritt; Weg zum Quelltext für die Basis der Images; ob die bisherige Historie des Repositorys mit veröffentlicht wird |
| Vor Version 1.0 | Umfang und Reihenfolge von Version 1.0 (Nr. 19); Pflege danach (Nr. 20) |

Zur Frage der KI-Hilfe: Ein Sprachmodell kann Formulierungen aus fremden Formularen wiedergeben; die Erklärung „ohne fremde Vorlage“ ließe sich dann nicht halten.

### Was ohne Fachleute ungeprüft bleibt

- **Mietrecht:** die Mustertexte, die Tabelle der Kündigungsfristen, das Mahnschreiben und die Mindestangaben der Abrechnung. Die Regeln stammen nur aus der Recherche.
- **Steuern:** der mitgelieferte Kontenplan-Vorschlag, das Buchungsmuster und die Zuordnung zur Anlage V. Im Modus „doppelt“ bestätigst du dein Schema vor dem ersten Buchungslauf selbst; die App zeigt dafür eine Vorschau der Buchungssätze, die du deinem Steuerberater vorlegen kannst. Im Modus „einfach“ gibt es keine Vorschau mit Konten; dort bestätigst du bei der Einrichtung einmal den Hinweis, dass der mitgelieferte Kontenplan-Vorschlag nicht steuerlich geprüft ist.
- **Datenschutz:** die Aufbewahrungsfristen außerhalb der steuerlichen Fristen, die du bei der Einrichtung selbst bestätigst und in der Oberfläche nur verlängern kannst, und vier offene Fragen: ob ein verbleibender Hashwert ohne Salz als Löschung gilt und ob Hashwerte außerhalb des Servers als personenbezogen gelten, ob die Historie je Nutzer eine Beschäftigtenkontrolle ist, ob aktive Sitzungen die volle IP-Adresse speichern dürfen und ob 13 Monate Backup-Aufbewahrung zu den Löschpflichten passen.

Die Aufträge lassen sich später nachholen, ohne den Plan umzubauen.

### Vorab-Tests

Zwölf Vorab-Tests prüfen die Annahmen des Plans mit Wegwerf-Prototypen, deren Code nicht ins Produkt übernommen wird. Drei bestimmen die Architektur: der Kern der Änderungshistorie, der Nutzerbezug innerhalb der Datenbanktransaktion und die Ressourcenmessung auf zwei Referenzgeräten. Elf müssen vor dem ersten Meilenstein bestanden sein; der zwölfte prüft Fachdaten wie Kontoauszüge und Messdienst-Abrechnungen und läuft begleitend, weil er an Material Dritter hängt. Sie stehen in Dokument 07.

## Die größten Risiken

- **Umfang.** Stufe 1 ist für eine Person sehr groß. Allein die Plattform macht grob ein Drittel aus.
- **Mustertexte ohne anwaltliche Prüfung.** Ein Mustertext kann unwirksame Klauseln enthalten. Wer ein Vertragsmuster herausgibt, kann dafür von Verbraucherverbänden auf Unterlassung in Anspruch genommen werden; ob der Hinweis „ungeprüft“ davor schützt, sagt keine Quelle. Der Plan liefert deshalb die Klauselthemen nicht mit, die Gerichte häufig für unwirksam erklären, zum Beispiel Schönheitsreparaturen und Kleinreparaturen.
- **Buchungsschema ohne Steuerberatung.** Ein falsch eingestellter Kontenplan fällt erst beim Steuerberater auf, und Buchungen lassen sich nur per Storno korrigieren.
- **Betrieb im Internet.** Die Anmeldeseite ist für jeden erreichbar; Fehler in Anmeldung und Websicherheit und verspätete Updates wiegen damit schwerer. Bisher ist niemand beauftragt, den Sicherheitskern gegenzulesen.
- **Kein Pilotnutzer.** Bankformate und Abrechnungen werden nur gegen Beispieldateien geprüft, nicht gegen echte Daten.
- **Der Kern der Änderungshistorie** ist ein sicherheitskritischer Eigenbau. Seine Sperre lässt Schreibvorgänge nacheinander laufen; wie stark das Massenläufe bremst, ist ungemessen.
- **Betreiber ohne externes Backup-Ziel.** Dann schützt die Prüfkette nicht gegen jemanden mit vollem Serverzugriff.

## Grenzen dieses Plans

- Nichts wurde gebaut, ausgeführt oder gemessen. Alle Angaben zu Arbeitsspeicher, Laufzeit und Umfang sind Schätzungen.
- Rechtsregeln stammen aus der Recherche und sind nicht am Gesetzestext geprüft.
- Versionsstände stammen aus dem Dezember 2026 und werden vor dem Baubeginn geprüft.
- Die sieben Plandokumente wurden von Agenten geschrieben, automatisch auf Quellen, Verweise und Form geprüft und von drei Prüfern gegengelesen. Deren 54 Befunde sind eingearbeitet. Zwei weitere Prüfer haben nur die geänderten Stellen nachgelesen; auch ihre 24 Befunde und 8 kleineren Hinweise sind eingearbeitet. Eine Schlussprüfung der zweiten Runde brachte 12 Befunde und 5 Hinweise, alle an Nachbarstellen, die nicht mitgezogen waren; sie sind eingearbeitet und nicht noch einmal gegengelesen. Die Entscheidungen vom 22.12.2026 wurden danach in zwei Runden eingearbeitet, und drei Prüfer haben alle Dateien quer gegeneinander gelesen; ihre 27 Befunde und die kleineren Hinweise sind eingearbeitet. Eine Schlussprüfung dieser Runde brachte 12 Befunde und 8 Hinweise, fast alle an Nachbarstellen; sie sind eingearbeitet und nicht noch einmal gegengelesen. Die Entscheidungen vom 23.12.2026 wurden danach eingearbeitet und von zwei Prüfern quer gelesen; ihre 22 Befunde und die kleineren Hinweise sind eingearbeitet. Eine Schlussprüfung dieser Korrekturen brachte 12 Befunde, fast alle an Nachbarstellen; sie sind eingearbeitet und nicht noch einmal gegengelesen.
